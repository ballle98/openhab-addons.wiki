# OpenWrt QEMU Validation on WSL

This guide creates a reproducible OpenWrt integration target for development of the openHAB DD-WRT binding. OpenWrt runs with its own kernel under QEMU/KVM, while lightweight Linux network namespaces simulate Ethernet clients that obtain DHCP leases from the router.

The lab remains inside WSL and does not bridge OpenWrt onto the physical home network.

Tracking issue: [ballle98/openhab-addons#79](https://github.com/ballle98/openhab-addons/issues/79)

## Lab topology

```text
QEMU user-mode NAT
        |
   OpenWrt WAN
   OpenWrt VM
   OpenWrt LAN 192.168.77.1/24
        |
   tap-openwrt
        |
   br-openwrt 192.168.77.2/24
      /      \
openHAB    Linux network namespaces
app build  client1, client2, ...
```

QEMU user-mode networking gives the WAN interface outbound access. A TAP interface and Linux bridge create an isolated LAN shared by OpenWrt, the openHAB app build, and simulated clients.

## Prerequisites

- Windows 11 with WSL2 on an x86-64 system
- A WSL distribution with systemd enabled
- Java 21 and Maven for the openHAB build
- Local checkouts of `openhab-addons` and `openhab-distro`
- An SSH key for the user running the openHAB app

Install the small set of required Linux packages:

```bash
sudo apt update
sudo apt install qemu-system-x86 qemu-utils iproute2 udhcpc curl gzip
```

### Enable nested virtualization

Create or update `%UserProfile%\.wslconfig` from Windows:

```ini
[wsl2]
nestedVirtualization=true
```

Apply the setting from PowerShell:

```powershell
wsl --shutdown
```

After restarting WSL, verify KVM:

```bash
grep -E 'vmx|svm' /proc/cpuinfo | head
sudo modprobe kvm_intel  # use kvm_amd on AMD
dmesg | grep -i kvm | tail
```

Some WSL installations load the kernel modules without creating device nodes. Create the nodes when they are absent:

```bash
sudo install -d -m 0755 /dev/net
[ -e /dev/kvm ] || sudo mknod -m 0660 /dev/kvm c 10 232
[ -e /dev/net/tun ] || sudo mknod -m 0666 /dev/net/tun c 10 200
sudo chgrp kvm /dev/kvm
sudo usermod -aG kvm "$USER"
```

Restart the WSL shell after changing group membership. Verify access:

```bash
test -r /dev/kvm -a -w /dev/kvm && echo "KVM is available"
test -r /dev/net/tun -a -w /dev/net/tun && echo "TUN/TAP is available"
```

Use `sg kvm` to start a shell with the new group membership if restarting the
WSL shell is inconvenient.

If KVM cannot be enabled, QEMU can run without `-enable-kvm` and `-cpu host`, but software emulation is significantly slower.

## Download OpenWrt

The commands below pin OpenWrt 24.10.8 and verify its published SHA-256 checksum. Use a directory in the WSL filesystem rather than `/mnt/c` for better disk performance.

```bash
mkdir -p "$HOME/openwrt-qemu"
cd "$HOME/openwrt-qemu"

curl -fLO https://downloads.openwrt.org/releases/24.10.8/targets/x86/64/openwrt-24.10.8-x86-64-generic-ext4-combined.img.gz
echo '23872c64fdb66d0765e0d17f71453a66e7a91e9ecb10606d5f738e6d166e14ae  openwrt-24.10.8-x86-64-generic-ext4-combined.img.gz' | sha256sum -c -
gzip -dk openwrt-24.10.8-x86-64-generic-ext4-combined.img.gz
qemu-img info openwrt-24.10.8-x86-64-generic-ext4-combined.img
```

GNU gzip may print `decompression OK, trailing garbage ignored` and return
status 2 for this image. It still writes the complete raw image. Continue only
after the checksum passes and `qemu-img info` identifies the output as a raw
disk image.

Keep the downloaded raw image unchanged and create a disposable copy-on-write overlay:

```bash
qemu-img create -f qcow2 \
  -F raw \
  -b "$HOME/openwrt-qemu/openwrt-24.10.8-x86-64-generic-ext4-combined.img" \
  "$HOME/openwrt-qemu/openwrt-validation.qcow2"
```

Delete and recreate only the overlay when a clean router is needed.

## Create the isolated LAN

The example uses `192.168.77.0/24`. Choose another private subnet if it conflicts with an existing route or VPN.

```bash
sudo ip link add br-openwrt type bridge
sudo ip address add 192.168.77.2/24 dev br-openwrt
sudo ip link set br-openwrt up

sudo ip tuntap add dev tap-openwrt mode tap user "$USER"
sudo ip link set tap-openwrt master br-openwrt
sudo ip link set tap-openwrt up
```

Docker commonly changes the host `FORWARD` policy to `DROP`. With bridge
netfilter enabled, that can silently discard DHCP broadcasts between the veth
clients and the TAP interface. If Docker's `DOCKER-USER` chain exists, allow
traffic only within this isolated bridge:

```bash
if sudo iptables -S DOCKER-USER >/dev/null 2>&1; then
  sudo iptables -C DOCKER-USER -i br-openwrt -o br-openwrt -j ACCEPT \
    2>/dev/null || \
    sudo iptables -I DOCKER-USER 1 \
      -i br-openwrt -o br-openwrt -j ACCEPT
fi

if sudo ip6tables -S DOCKER-USER >/dev/null 2>&1; then
  sudo ip6tables -C DOCKER-USER -i br-openwrt -o br-openwrt -j ACCEPT \
    2>/dev/null || \
    sudo ip6tables -I DOCKER-USER 1 \
      -i br-openwrt -o br-openwrt -j ACCEPT
fi
```

## Start OpenWrt

Run QEMU as the regular WSL user:

```bash
cd "$HOME/openwrt-qemu"

qemu-system-x86_64 \
  -machine q35,accel=kvm \
  -enable-kvm \
  -cpu host \
  -smp 1 \
  -m 384 \
  -drive file=openwrt-validation.qcow2,if=none,id=d0,format=qcow2 \
  -device ide-hd,drive=d0,bus=ide.0 \
  -netdev tap,id=lan,ifname=tap-openwrt,script=no,downscript=no \
  -device e1000,netdev=lan,mac=02:00:00:00:00:01 \
  -netdev user,id=wan \
  -device e1000,netdev=wan,mac=02:00:00:00:00:02 \
  -nographic
```

The first virtual NIC is the LAN and the second is the WAN. Check this mapping at the OpenWrt console before continuing:

```sh
ip link
uci show network
```

Configure a non-conflicting LAN address and set a root password:

```sh
uci set network.lan.ipaddr='192.168.77.1'
uci set network.lan.netmask='255.255.255.0'
uci commit network
/etc/init.d/network restart
passwd
```

From another WSL terminal, verify access and install the development SSH key:

```bash
ping -c 3 192.168.77.1
ssh-copy-id root@192.168.77.1
ssh root@192.168.77.1
```

After key authentication works, disable password authentication:

```bash
ssh root@192.168.77.1 \
  "uci set dropbear.@dropbear[0].PasswordAuth='off'; \
   uci set dropbear.@dropbear[0].RootPasswordAuth='off'; \
   uci commit dropbear; /etc/init.d/dropbear restart"
ssh -o BatchMode=yes root@192.168.77.1 true
```

Exit QEMU with <kbd>Ctrl</kbd>+<kbd>A</kbd>, then <kbd>X</kbd>.

## Simulate home-network clients

Linux network namespaces are much lighter than additional VMs or containers. Each namespace has its own network stack and MAC address, and `udhcpc` obtains a real lease from OpenWrt.

Create the first client:

```bash
sudo ip netns add client1
sudo ip link add client1-host type veth peer name eth0 netns client1
sudo ip link set client1-host master br-openwrt
sudo ip link set client1-host up

sudo ip netns exec client1 ip link set lo up
sudo ip netns exec client1 ip link set eth0 address 02:00:00:00:01:01
sudo ip netns exec client1 ip link set eth0 up
sudo ip netns exec client1 udhcpc -i eth0 -x hostname:client1 -q -n
sudo ip netns exec client1 ping -c 3 192.168.77.1
sudo ip netns exec client1 curl --max-time 12 --head http://1.1.1.1
```

The HTTP request confirms that OpenWrt forwards and masquerades client TCP
traffic through QEMU's user-mode WAN. Public ICMP ping from a LAN client may
fail because QEMU user-mode networking does not forward every ICMP case; that
does not by itself indicate a broken OpenWrt forwarding path.

Inspect its state:

```bash
sudo ip netns exec client1 ip address show dev eth0
sudo ip netns exec client1 ip route
ssh root@192.168.77.1 'cat /tmp/dhcp.leases; ip neigh show dev br-lan'
```

Create more clients by changing all three of the namespace name, hostname, and MAC address. For example, use `client2`, `hostname:phone`, and `02:00:00:00:01:02`.

Useful state transitions include:

```bash
# Make a client disappear without deleting it
sudo ip netns exec client1 ip link set eth0 down

# Bring it back and renew DHCP
sudo ip netns exec client1 ip link set eth0 up
sudo ip netns exec client1 udhcpc -i eth0 -x hostname:client1 -q -n

# Generate traffic for interface counters and neighbor discovery
sudo ip netns exec client1 ping -c 20 192.168.77.1

# Remove the client completely
sudo ip netns delete client1
```

These clients validate wired/DHCP behavior. They do not emulate an 802.11 radio, `iwinfo` association output, or RSSI. Use captured command fixtures, `mac80211_hwsim`, or physical OpenWrt hardware for wireless validation.

## Build and run the openHAB app

Build the binding from the `openhab-addons` repository root:

```bash
mvn clean install -pl :org.openhab.binding.ddwrt
```

The app launcher must include the binding as a runtime dependency. Use the `18282-ddwrt`
branch of `openhab-distro`, which already carries it, instead of editing `main` by hand:

```bash
git -C openhab-distro switch 18282-ddwrt
git -C openhab-distro fetch origin && git -C openhab-distro rebase origin/main
```

That branch adds the dependency below to `openhab-distro/launch/app/pom.xml`, adds the
`-runrequires` entry further down, enables TRACE logging for the binding, and moves the
app to port 18080. If you are on another branch, add both entries yourself:

```xml
<dependency>
  <groupId>org.openhab.addons.bundles</groupId>
  <artifactId>org.openhab.binding.ddwrt</artifactId>
  <version>${project.version}</version>
  <scope>runtime</scope>
</dependency>
```

The `18282-ddwrt` branch also carries this entry in `-runrequires` in
`openhab-distro/launch/app/app.bndrun`; add it on any other branch:

```text
bnd.identity;id='org.openhab.binding.ddwrt'
```

Resolve the runtime after changing dependencies:

```bash
cd openhab-distro/launch/app
mvn install -DwithResolver
```

Do not manually maintain the generated `-runbundles` entries. Start the app:

```bash
mvn bnd-run:run
```

Create `runtime/conf/things/openwrt-validation.things`:

```java
Bridge ddwrt:network:qemu "QEMU OpenWrt Lab" [
    hostnames="192.168.77.1",
    user="root",
    refreshInterval=10
]
```

The binding uses the SSH keys of the user running Maven. Verify `ssh root@192.168.77.1` works without prompting before debugging the binding.

## Validation checklist

- The device is detected as OpenWrt from `/etc/motd` and `/etc/openwrt_release`.
- Model, firmware, uptime, load, WAN IP, and interface counters update.
- `ubus subscribe log` or `logread -f` produces live events without orphaned processes.
- A namespace client appears in `/tmp/dhcp.leases` and `ip neigh`.
- Client discovery reports the simulated hostname, MAC address, and IP address.
- Taking a namespace interface down eventually changes client presence.
- `nft list ruleset` is parsed from the real OpenWrt `fw4` ruleset.
- Restarting networking recovers without recreating the Thing.
- Rebooting OpenWrt causes an offline transition followed by recovery.
- Recreating the qcow2 overlay returns the lab to a clean baseline.

Stock QEMU x86 hardware does not provide a Wi-Fi radio or a useful thermal sensor. Missing radio and CPU-temperature data are expected and should not fail this validation profile.

## Inspect OpenWrt while testing

```bash
ssh root@192.168.77.1 'ubus call system board'
ssh root@192.168.77.1 'ubus call network.interface.lan status'
ssh root@192.168.77.1 'cat /tmp/dhcp.leases'
ssh root@192.168.77.1 'ip neigh show'
ssh root@192.168.77.1 'nft list ruleset'
ssh root@192.168.77.1 'logread -f'
```

## Clean up

Stop QEMU before removing its TAP interface:

```bash
sudo ip netns delete client1 2>/dev/null || true
sudo iptables -D DOCKER-USER -i br-openwrt -o br-openwrt -j ACCEPT \
  2>/dev/null || true
sudo ip6tables -D DOCKER-USER -i br-openwrt -o br-openwrt -j ACCEPT \
  2>/dev/null || true
sudo ip link delete tap-openwrt 2>/dev/null || true
sudo ip link delete br-openwrt 2>/dev/null || true
```

To reset OpenWrt, remove only the overlay and create a new one:

```bash
rm "$HOME/openwrt-qemu/openwrt-validation.qcow2"
qemu-img create -f qcow2 \
  -F raw \
  -b "$HOME/openwrt-qemu/openwrt-24.10.8-x86-64-generic-ext4-combined.img" \
  "$HOME/openwrt-qemu/openwrt-validation.qcow2"
```

## References

- [DD-WRT binding OpenWrt QEMU validation issue](https://github.com/ballle98/openhab-addons/issues/79)
- [OpenWrt in QEMU](https://openwrt.org/docs/guide-user/virtualization/qemu)
- [OpenWrt 24.10.8 x86-64 images](https://downloads.openwrt.org/releases/24.10.8/targets/x86/64/)
- [WSL advanced configuration](https://learn.microsoft.com/windows/wsl/wsl-config)
- [openHAB generic development environment](https://www.openhab.org/docs/developer/ide/generic.html)
