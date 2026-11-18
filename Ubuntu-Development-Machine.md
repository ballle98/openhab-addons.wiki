# Ubuntu Development Machine

This guide sets up an Ubuntu workstation that can build, test, and debug openHAB
add-ons - the DD-WRT binding is the worked example - and drive the work with AI coding
agents.

Verified on Ubuntu 26.04.1 LTS (Resolute Raccoon), x86-64, November 2026.

## What you end up with

- JDK 21 and a working Maven wrapper in both `openhab-addons` and `openhab-distro`
- A sibling checkout layout that the VS Code workspace files require
- The dotfiles workspace: build, run, and debug tasks for a binding
- An agent setup that reads durable context per workspace instead of re-deriving it
  every session

## 1. Toolchain

Only a JDK is strictly required. Maven comes from each repository's own wrapper, which
downloads its distribution on first use.

```
sudo apt-get update
sudo apt-get install -y openjdk-21-jdk-headless unzip
```

`unzip` is easy to miss: the Maven wrapper needs it to unpack the distribution, and
some Ubuntu images do not ship it. A missing `unzip` is also what produces the
misleading wrapper error described in section 4.

Verify:

```
java -version        # openjdk 21.0.x
javac -version
```

`openhab-addons` sets `oh.java.version` and `maven.compiler.release` to 21 in the root
`pom.xml`. Do not substitute a newer default JDK just because it is available; the
build plugins lag behind. The `j17` profile is the only supported fallback.

Export `JAVA_HOME`, and persist it in a host-local shell fragment:

```
export JAVA_HOME=/usr/lib/jvm/java-21-openjdk-amd64
export PATH="$JAVA_HOME/bin:$PATH"
```

`openhab-distro/mvnw` refuses to start without `JAVA_HOME`, even when `java` is on
`PATH`.

## 2. Checkout layout

The VS Code workspace files reference repositories by relative path
(`../../../openhab-addons/...`), so they must be siblings under `~/git`:

```
mkdir -p ~/git && cd ~/git
git clone https://github.com/openhab/openhab-addons.git
git clone https://github.com/openhab/openhab-distro.git
git clone https://github.com/ballle98/dotfiles.git
```

A partial clone keeps the initial download manageable while preserving history:

```
git clone --filter=blob:none https://github.com/openhab/openhab-addons.git
```

### Use the `18282-ddwrt` branch of `openhab-distro`

For DD-WRT work, do **not** run the app from `openhab-distro` main. Switch to the
`18282-ddwrt` branch, which is what makes the demo app usable for this binding:

- adds `org.openhab.binding.ddwrt` to `launch/app/pom.xml` and to the `-runrequires`
  list in `app.bndrun` (plus the UPnP/mDNS core bundles the discovery code needs)
- turns on TRACE logging for the binding in `runtime/log4j2.xml`, so the
  device-discovery chatter is visible in the log
- moves the HTTP port to **18080**, so a dev instance does not collide with a real
  openHAB on 8080

```
git -C ~/git/openhab-distro switch 18282-ddwrt
```

The branch carries two commits on top of main and is not rebased automatically, so bring
it up to date before building:

```
git -C ~/git/openhab-distro fetch origin
git -C ~/git/openhab-distro rebase origin/main
```

The branch has no upstream tracking configured, so `git status` will not tell you how far
behind it is - compare against `origin/main` yourself.

## 3. The dotfiles workspace

The dotfiles repository carries the editor workspaces, build tasks, and per-workspace
agent context:

- `vscode/workspaces/*.code-workspace` - multi-root workspaces, one per product area
- `agents/<workspace>/AGENTS.md` - durable host and build context, plus `handoffs/`
- `shell/bashrc.d/` - ordered bash fragments, with `99-local.sh` as the untracked
  escape hatch for host-specific settings
- `bin/` - helper scripts that operate on the sibling checkouts

Install the shell config once:

```
cd ~/git/dotfiles
[ -e ~/.bashrc.pre-dotfiles ] || cp ~/.bashrc ~/.bashrc.pre-dotfiles
ln -sf "$PWD/shell/bashrc" ~/.bashrc
cp shell/bashrc.d/99-local.sh.example shell/bashrc.d/99-local.sh
```

`99-local.sh` is gitignored. Keep `JAVA_HOME`, hostnames, and tokens there, never in a
tracked fragment.

Open the DD-WRT workspace:

```
code ~/git/dotfiles/vscode/workspaces/org.openhab.binding.ddwrt.code-workspace
```

For the DD-WRT binding the workspace defines:

| Task | What it runs |
| --- | --- |
| `Maven Install` (default build) | `./mvnw install -fae -Dmaven.compiler.failOnError=false -pl :org.openhab.binding.ddwrt` |
| `Maven clean install` | the same with `clean` |
| `Maven Install kar` | `install karaf:kar -DskipTests -DskipChecks` |
| `Maven CI Verify` | `clean verify -B -T 1.5C -U -am -amd`, BOM/index modules included, features/karaf excluded |
| `mvn Spotless (Fix codestyle)` | `spotless:apply` |
| `Maven app run` / `Maven app clean run` | `bnd-run:run` against `openhab-distro/launch/app` |
| `Maven app debug` | `-D-runjdb=10001 bnd-run:run`, then waits on `localhost:10001` |
| `Attach to openHAB` (launch config) | attaches the debugger to `localhost:10001` |
| `reset userdata` | deletes `openhab-distro/launch/app/runtime/userdata/*` |

Two task defects are worth knowing before trusting them:

- `Maven skip checks install` runs from the `openhab-addons` root but passes
  `-f ../../pom.xml`, which resolves to `~/pom.xml`. Drop the `-f`.
- `Export full git diff with timestamp` diffs against `git merge-base @{u} HEAD`, so
  the branch needs an upstream, and it writes the dump into the `openhab-addons` root.

## 4. Build and test a binding

Run from the `openhab-addons` root, never from inside the bundle directory:

```
./mvnw install -pl :org.openhab.binding.ddwrt -DskipChecks
./mvnw test   -pl :org.openhab.binding.ddwrt
```

`-DskipChecks` skips static code analysis and license checks while iterating. Before a
pull request, run the full set:

```
./mvnw clean install -pl :org.openhab.binding.ddwrt
```

The code analysis report lands in
`bundles/org.openhab.binding.ddwrt/target/code-analysis/report.html`.

The same commands work for any binding by swapping the artifact id, for example
`:org.openhab.binding.astro`, and several can be built at once:

```
./mvnw install -pl :org.openhab.binding.ddwrt,:org.openhab.binding.astro
```

### Memory

`Maven CI Verify` uses `-T 1.5C`. On a machine with only a few GB of usable RAM, drop
to `-T1` or no `-T`, or the JVM and the static analysis plugin will thrash. Check
first:

```
free -g
```

### The wrapper checksum error

If `./mvnw` fails with:

```
Failed to validate Maven distribution SHA-256, your Maven distribution might be compromised.
```

the download was incomplete, not tampered with: the wrapper pins both the Maven version
and its checksum in `.mvn/wrapper/maven-wrapper.properties`. Install `unzip`, delete the
partial cache, and retry:

```
sudo apt-get install -y unzip
rm -rf ~/.m2/wrapper/dists/apache-maven-3.9.16
./mvnw -v
```

### `karaf:verify` fails to resolve ASM

A build that passes spotless, checkstyle, PMD, and SpotBugs and then fails with:

```
[ERROR] Failed to execute goal org.apache.karaf.tooling:karaf-maven-plugin:...:verify
        (karaf-feature-verification) ... Feature resolution failed for [openhab-binding-...]
[ERROR] ... missing requirement ... osgi.wiring.package;
        filter:="(&(osgi.wiring.package=org.objectweb.asm)(version>=9.10.0)(!(version>=10.0.0)))"
```

is almost always a stale checkout, not a broken environment. The core snapshot resolved
from `openhab-snapshot` moves faster than the add-ons `asm.version` pin, so an old commit
demands a newer ASM than it bundles. Confirm before touching anything else:

```
git -C ~/git/openhab-addons rev-list --count HEAD..origin/main
grep -n "<asm.version>" ~/git/openhab-addons/pom.xml
```

If the branch is behind, fast-forward and rebuild:

```
git -C ~/git/openhab-addons fetch origin
git -C ~/git/openhab-addons merge --ff-only origin/main
./mvnw -pl :org.openhab.binding.ddwrt install -DskipTests
```

`-DskipChecks` does not skip this gate and `karaf-maven-plugin` exposes no skip property,
so chasing a `-D` flag wastes time.

## 5. Run and debug the app

The distro app is a Maven project with a bnd launcher:

```
cd ~/git/openhab-distro/launch/app
~/git/openhab-distro/mvnw -f pom.xml bnd-resolver:resolve     # after dependency changes
~/git/openhab-distro/mvnw -f pom.xml bnd-run:run
```

For a debug session, start with `-D-runjdb=10001` and attach a JDWP client to port
10001; the `Maven app debug` task and the `Attach to openHAB` launch configuration do
exactly that. Do not hand-edit the generated `-runbundles` block; re-resolve instead.

`bnd-resolver:resolve` succeeds even when the app does not contain your binding. On
`openhab-distro` main the binding dependency in `launch/app/pom.xml` is still commented
out and `app.bndrun` lists it nowhere, so the resolver happily reports success while the
app starts without DD-WRT. That is the whole reason for the `18282-ddwrt` branch - check
the app actually carries the binding before debugging a "binding missing" symptom:

```
git -C ~/git/openhab-distro rev-parse --abbrev-ref HEAD      # expect 18282-ddwrt
grep -c ddwrt ~/git/openhab-distro/launch/app/pom.xml        # expect 1, main gives 0
```

On that branch the app listens on **18080** (`org.osgi.service.http.port` in
`app.bndrun`), not the usual 8080. If you add more bundles, put them in both `pom.xml`
and `-runrequires`, then re-resolve - never hand-edit the generated `-runbundles` block.

### The default port is 18080, not 8080

The branch moves the default HTTP port from 8080 to **18080** so the demo app can be
deployed on a machine that already runs openHAB - the two do not fight over the port,
and the dev instance can talk to a real one on 8080. The UI is therefore at
**http://localhost:18080**, and `http://localhost:8080` refusing the connection is
expected rather than a broken build. Check what is actually listening before you start
debugging the binding:

```
ss -ltnp | grep -E ':18080|:8080'                       # expect one java listener on 18080
curl -s -o /dev/null -w '%{http_code}\n' http://localhost:18080/   # expect 200
```

The startup log is not a useful signal here - it prints no URL, and the bundles can all
reach `active` while you are looking at the wrong port.

`clean run` deletes `target/` but not `runtime/userdata/`, so `jsondb/users.json` can
still hold OAuth client redirect URLs pointing at `http://localhost:8080` from before
the port change. If login or onboarding misbehaves, run the `reset userdata` task (or
clear `runtime/userdata/*`) and redo onboarding at 18080.

## 6. Coding with AI agents

The `agents/` tree exists so that an assistant starts a session already knowing the
host, the branches, and the failure modes.

### Context files

- `AGENTS.md` at the repository root: rules that apply everywhere - style, commit
  trailers, safety.
- `agents/<workspace>/AGENTS.md`: verified environment facts for one workspace -
  toolchain versions, branch state, task gotchas, open blockers.
- `agents/<workspace>/handoffs/YYYY-MM-DD-HHMM-<topic>.md`: session handoffs. Record
  commands run and what failed, then fold the durable parts back into `AGENTS.md` and
  delete the handoff.

The rule that keeps this trustworthy: do not write a fact down until it has been
observed. A context file that says "no JDK was installed at the time" is worth more
than one that claims a build succeeded.

### opencode

[opencode](https://opencode.ai) is the terminal agent used with these workspaces. It
reads `AGENTS.md` from the session directory upward, so start it inside the workspace
folder you are working on:

```
cd ~/git/dotfiles/agents/org.openhab.binding.ddwrt
opencode
```

Register providers and models once, then choose a model per session:

```
opencode auth login          # store a provider key (Anthropic, OpenAI, Google, ...)
opencode models              # list the models the provider exposes
```

A repository-local `.opencode/opencode.json` pins models, loads plugins, and - the part
that matters for multi-root workspaces - grants file access outside the session root:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "plugins": ["opencode-planner"],
  "permissions": [
    { "action": "external_directory", "resource": "~/git/openhab-addons/*", "effect": "allow" },
    { "action": "external_directory", "resource": "~/git/openhab-distro/*", "effect": "allow" },
    { "action": "read", "resource": "~/git/*/*", "effect": "allow" },
    { "action": "edit", "resource": "~/git/openhab-addons/*", "effect": "allow" },
    { "action": "edit", "resource": "~/git/openhab-distro/*", "effect": "allow" }
  ],
  "references": {
    "addons-ddwrt": {
      "path": "~/git/openhab-addons/bundles/org.openhab.binding.ddwrt",
      "description": "DD-WRT binding source"
    }
  }
}
```

Without the `external_directory` entries the sibling checkouts count as external and
reads are rejected rather than prompted. `references` only aids discovery; the
permission list is what grants access.

### Rules that keep agent changes mergeable

- Let the agent run `spotless:apply` and the real build before reviewing the diff;
  openHAB's formatter is opinionated and CI rejects drift.
- Keep secrets and provider keys out of the repository. `99-local.sh`,
  `.opencode/opencode.json`, and `runtime/` are host-local.
- Commits carry `Assisted-by: <Tool>:<Model>` and `Signed-off-by:` trailers; the
  workspaces enable `git.alwaysSignOff`.
- Treat `rm -rf`, `rsync --delete`, and anything that touches a router or remote host
  as confirm-before-run.

VS Code with GitHub Copilot works on the same files and reads the same `AGENTS.md`
context; the shell tasks assume the VS Code task runner either way.

## 7. Quick verification

```
java -version
~/git/openhab-addons/mvnw -v
git -C ~/git/openhab-addons status -sb
~/git/openhab-addons/mvnw -q -pl :org.openhab.binding.ddwrt test
```

On the machine this guide was written from, `./mvnw -pl :org.openhab.binding.ddwrt test`
reports 105 tests with zero failures in 24 s, and a full
`install -DskipTests` takes 1m26s including static analysis.

## References

- openHAB add-ons build instructions: https://github.com/openhab/openhab-addons#command-line-build
- openHAB generic IDE setup: https://www.openhab.org/docs/developer/ide/generic.html
- dotfiles workspace and agent context: https://github.com/ballle98/dotfiles
- Router lab for this machine: [OpenWrt QEMU Validation on WSL](wiki/OpenWrt-QEMU-Validation-on-WSL)
- opencode documentation: https://opencode.ai/docs
