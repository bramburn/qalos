---
sidebar_position: 7
---

# Cuttlefish on a local Linux box (verified AOSP 15 baseline)

This page records a **fully verified, end-to-end working setup**: AOSP 15
built from source and running as a Cuttlefish virtual device on a bare-metal
Ubuntu 24.04 box, driven entirely by the build tree's own host tools.

Everything here was executed and confirmed on 2026-12-13. It is the reference
baseline for "what working looks like" — when something breaks, compare
against this.

## What was verified

| Item | Value |
| --- | --- |
| Host OS | Ubuntu 24.04.5 LTS, kernel 7.0.0-44-generic |
| CPU / RAM / disk | AMD 32 cores (SVM, nested=1) / 60 GB / 916 GB NVMe (3x) |
| AOSP branch | `android15-qpr2-release` |
| `BUILD_ID` | `BP1A.250505.005` |
| Build target | `aosp_cf_x86_64_phone-bp1a-userdebug` |
| Build time | **2 h 15 m** with `m -j24` |
| Source tree | ~132 GB (partial clone) + ~116 GB `out/` |
| Runtime | Cuttlefish VM booted, `sys.boot_completed=1` |
| ADB | `adb -s 127.0.0.1:6520 shell` works |
| WebRTC | `https://localhost:8443` returns HTTP 200 |
| Device props | `ro.build.version.release=15`, `ro.hardware=cutf_cvm` |

:::note Relationship to qalos products
qalos pins AOSP at `android-15.0.0_r1` and builds the `qalos_emulator`
product. This page documents the plain-AOSP `aosp_cf_x86_64_phone`
cuttlefish target on `android15-qpr2-release` — the build path that was
verified working. The **host-side Cuttlefish setup below is identical** for
any AOSP 15 target, including `qalos_emulator`; only the `lunch` combo and
the product output directory change.
:::

## Why the `/a/` authenticated endpoint matters

This is the single most important finding on this page. If you take one thing
away, take this.

`repo init` with the **anonymous** manifest URL works fine for fetching, but
with `--partial-clone --clone-filter=blob:none` git fetches blobs **lazily**,
on demand, long after `repo sync` reports success. Those lazy fetches run
against the project's `remote.<name>.url`.

If that URL is the anonymous one (`https://android.googlesource.com/...`),
your Gerrit auth cookies are **silently ignored** (they only take effect under
the `/a/` prefix), so you hit unauthenticated rate limits. The symptom is a
burst of errors at the end of the sync:

```text
error.GitError: Cannot checkout device/generic/goldfish: Cannot initialize work tree for device/generic/goldfish
error.GitError: Cannot checkout platform/external/libchrome: Cannot initialize work tree for platform/external/libchrome
...
```

`repo sync` then exits **successfully**, leaving those projects with a `.git`
directory, a valid `HEAD`, and an **empty working tree**. The next build dies
with confusing "undefined module" errors:

```text
error: frameworks/base/Android.bp:637:1: "ext" depends on undefined module "libphonenumber-platform".
error: packages/modules/adb/Android.bp:266:1: "libadb_host" depends on undefined module "libopenscreen-discovery".
```

### The fix

Init against the `/a/` endpoint and make every existing project use it too:

```bash
# 1. Point the manifest at the authenticated endpoint.
repo init -u https://android.googlesource.com/a/platform/manifest \
  -b android15-qpr2-release \
  --partial-clone --clone-filter=blob:none --no-clone-bundle

# 2. Rewrite remote URLs of projects already on disk (repo only rewrites
#    ones it re-clones). Run from the AOSP root.
while IFS= read -r d; do
  url=$(git --git-dir="$d" config --get remote.aosp.url 2>/dev/null || true)
  if [ -n "$url" ] \
     && [[ "$url" == https://android.googlesource.com/* ]] \
     && [[ "$url" != https://android.googlesource.com/a/* ]]; then
    git --git-dir="$d" config remote.aosp.url \
      "${url/https:\/\/android.googlesource.com\//https://android.googlesource.com/a/}"
  fi
done < <(find .repo/projects -name "*.git" -type d)

# 3. Re-sync. The 13 failed projects were deleted by repo, so they
#    re-clone from scratch — this time through /a/ with cookies attached.
repo sync -c -j16 --optimized-fetch --no-clone-bundle --retry-fetches=5 --no-auto-gc
```

`~/.gitcookies` must hold the `/a/` auth cookies and `~/.gitconfig` must set
`http.cookiefile`. Verify the endpoint works before syncing:

```bash
git ls-remote https://android.googlesource.com/a/platform/external/libchrome | head -3
```

A digest `HEAD` line back means auth is good.

:::tip Why `fetch=".."` makes this propagate
AOSP's own `default.xml` defines `<remote name="aosp" fetch=".." />`. The `..`
resolves **relative to the manifest URL**, so initializing with
`/a/platform/manifest` gives every project an `/a/...` URL automatically.
:::

## Step 1 — host packages (Ubuntu 24.04 adjustments)

The package list in `local-build.md` targets 22.04. On **24.04** two entries
must change:

- `libncurses5` no longer exists → use `libncurses6` (plus `libncurses-dev`,
  which is already listed).
- AOSP 15 builds fine with OpenJDK 21, which is what 24.04 ships.

```bash
sudo apt-get update
sudo apt-get install -y git git-lfs curl python3 gnupg flex bison build-essential \
  zip unzip zlib1g-dev libc6-dev-i386 libncurses6 libncurses-dev \
  x11proto-core-dev libx11-dev lib32z1-dev libgl1-mesa-dev \
  libxml2-utils xsltproc fontconfig ccache lz4 imagemagick rsync \
  openjdk-21-jdk-headless openjdk-21-jdk gcc-multilib g++-multilib \
  libssl-dev libelf-dev device-tree-compiler bc cpio kmod
```

```bash
java -version    # expect 21.x
ccache --version # expect 4.9+
```

## Step 2 — git auth and the repo launcher

```bash
# /a/ (auth) cookies for android.googlesource.com, valid long-term
cp .gitcookies ~/.gitcookies && chmod 0600 ~/.gitcookies
cp .gitconfig  ~/.gitconfig    # already sets http.cookiefile

mkdir -p ~/bin
cp bin/repo ~/bin/repo && chmod a+x ~/bin/repo
export PATH="$HOME/bin:$PATH"
repo --version   # 2.74.x
```

Keep that `PATH` line in `~/.bashrc` (guarded, so it doesn't duplicate):

```bash
grep -q 'HOME/bin' ~/.bashrc || \
  printf '\n[ -d "$HOME/bin" ] && export PATH="$HOME/bin:$PATH"\n' >> ~/.bashrc
```

## Step 3 — sync

```bash
mkdir -p ~/aosp15 && cd ~/aosp15

repo init -u https://android.googlesource.com/a/platform/manifest \
  -b android15-qpr2-release \
  --partial-clone --clone-filter=blob:none --no-clone-bundle

repo sync -c -j16 --optimized-fetch --no-clone-bundle --retry-fetches=5 --no-auto-gc
```

`-j16` is safe here **because** the fetches are authenticated. Unauthenticated
fetches hit per-IP limits and start returning `RESOURCE_EXHAUSTED` / HTTP 429
around `-j16`, which is why `AGENTS.md` §5.1 recommends `-j8` for the default
flow.

Expect ~30–40 min for the first sync and ~1000+ projects / ~132 GB.

### Post-sync sanity check (do not skip)

`repo sync` exiting 0 does **not** mean every project has files on disk. Check
for projects that have a `HEAD` commit but an empty working tree:

```bash
cd ~/aosp15
for gitdir in $(find .repo/projects -name "*.git" -type d); do
  rel="${gitdir#.repo/projects/}"; rel="${rel%.git}"
  if git --git-dir="$gitdir" rev-parse HEAD >/dev/null 2>&1; then
    if [ "$(find "$rel" -maxdepth 1 -mindepth 1 ! -name .git 2>/dev/null | wc -l)" -eq 0 ]; then
      files=$(git --git-dir="$gitdir" ls-tree -r HEAD 2>/dev/null | wc -l)
      [ "$files" -gt 0 ] && echo "EMPTY (should have $files files): $rel"
    fi
  fi
done
```

Anything printed is a broken checkout. Fix each one (this also lazy-fetches the
missing blobs):

```bash
cd ~/aosp15/<path>
rm -f .git/index.lock        # stale lock from an interrupted checkout
git checkout -f HEAD
```

:::note Benign "empty" projects
Some AOSP projects are genuinely empty placeholders whose only commit is
`Initial empty repository` — e.g. `prebuilts/module_sdk/Profiling`,
`trusty/user/app/authmgr`, `external/chromium-crossbench`. They are fine and
the check above skips them (it compares against `ls-tree`).
:::

## Step 4 — build

### The three-field `lunch` combo

AOSP 15 rejects the old two-field form:

```text
Invalid lunch combo: aosp_cf_x86_64_phone-userdebug
Valid combos must be of the form <product>-<release>-<variant>
```

The three fields are `<product>-<release>-<variant>`. The **release** segment
is a flag-release label, not a build id. On `android15-qpr2-release`:

| Release label | Meaning |
| --- | --- |
| `bp1a` | Android 15 QPR2 — matches `BUILD_ID=BP1A...` |
| `aosp_current` | alias for `bp1a` (`build/release/release_config_map.textproto`) |
| `trunk_staging` | also present, but pairs with newer host tools |
| `ap2a` / `ap3a` / `ap4a` | earlier Android 15 releases |

Check what your tree actually has:

```bash
ls build/release/release_configs/
cat build/release/release_config_map.textproto   # aliases: aosp_current -> bp1a
```

### Build it

```bash
cd ~/aosp15
source build/envsetup.sh
lunch aosp_cf_x86_64_phone-bp1a-userdebug
m -j24
```

Bound Soong's memory (it spikes to 30+ GB and gets OOM-killed otherwise):

```bash
export GOMEMLIMIT=16GiB GOGC=80
```

Backgrounded, with a log, is the ergonomic form:

```bash
cat > ~/bin/aosp-build <<'EOF'
#!/usr/bin/env bash
set -uo pipefail
: "${AOSP_ROOT:=$HOME/aosp15}"
: "${LUNCH_COMBO:=aosp_cf_x86_64_phone-bp1a-userdebug}"
: "${JOBS:=24}"
cd "$AOSP_ROOT" || exit 1
export GOMEMLIMIT=16GiB GOGC=80
LOG="$HOME/aosp-build-$(date +%Y%m%d-%H%M).log"
nohup bash -c "set -o pipefail; source build/envsetup.sh; lunch $LUNCH_COMBO; m -j$JOBS" \
  > "$LOG" 2>&1 &
echo $! > /tmp/aosp-build.pid
echo "PID=$(cat /tmp/aosp-build.pid) LOG=$LOG"
EOF
chmod +x ~/bin/aosp-build && ~/bin/aosp-build
```

Progress and completion:

```bash
LOG=$(ls -t ~/aosp-build-*.log | head -1)
grep -oE '\[ *[0-9]+% +[0-9]+/[0-9]+\]' "$LOG" | tail -1   # percent
grep -cE '^(error|FAILED)' "$LOG"                          # error count
tail -1 "$LOG"                                             # final status
```

A good build ends with:

```text
[100% 195545/195545] Install: out/host/linux-x86/cvd-host_package.stamp
#### build completed successfully (02:15:25 (hh:mm:ss)) ####
```

`Build sandboxing disabled due to nsjail error` is normal and harmless on
this host — the build proceeds unsandboxed.

### Artifacts

| Path | Contents |
| --- | --- |
| `out/target/product/vsoc_x86_64/` | `super.img`, `boot.img`, `init_boot.img`, `product.img`, `system_dlkm.img`, `ramdisk.img`, … |
| `out/host/linux-x86/bin/` | `launch_cvd` (→ `cvd_internal_start`), `run_cvd`, `stop_cvd`, `assemble_cvd`, `casimir_control_server`, `console_forwarder`, `crosvm` |
| `out/host/linux-x86/etc/` | `bootloader_x86_64/`, `openwrt/`, `cvd_config/`, AVB test keys |

Note `launch_cvd` in the tree is a **symlink to `cvd_internal_start`** — it is
generated at build time, not tracked as a source file. Seeing the symlink is
proof the cuttlefish host targets built.

## Step 5 — Cuttlefish host setup

Two rules that make this much easier than the upstream docs suggest:

1. **Install the debs only for system scaffolding.** `cuttlefish-base` and
   `cuttlefish-user` give you groups, udev rules, the systemd bridge service,
   and the `cvd` CLI. Do **not** use the `launch_cvd` / `run_cvd` /
   `assemble_cvd` they install into `/usr/lib/cuttlefish-common/bin/` — use
   the ones your build just produced.
2. **Run the tree's host tools, not the package's.** They are matched to your
   images by construction. (This is exactly why `AGENTS.md` pins
   `android15-qpr2-release`: `android17-qpr2-release` replaced these binaries
   with stubs that print `Migrated executable ... go/cf-host-tool-mixing`.)

### 5a. Register Google's apt repo and install

`cuttlefish-base` / `cuttlefish-user` are published to an Artifact Registry
repo, not Ubuntu's archive:

```bash
sudo curl -fsSL https://us-apt.pkg.dev/doc/repo-signing-key.gpg \
  -o /etc/apt/trusted.gpg.d/artifact-registry.asc
sudo chmod a+r /etc/apt/trusted.gpg.d/artifact-registry.asc
echo "deb https://us-apt.pkg.dev/projects/android-cuttlefish-artifacts android-cuttlefish main" \
  | sudo tee -a /etc/apt/sources.list.d/artifact-registry.list
sudo apt-get update
sudo apt-get install -y cuttlefish-base cuttlefish-user
```

Current published version at time of writing: **1.57.15**. Verify:

```bash
dpkg -s cuttlefish-base | grep ^Version
getent group cvdnetwork      # created by the package
systemctl is-active cuttlefish-host-resources.service   # should be active
ip link show cvd-ebr; ip link show cvd-wbr              # bridges created by it
```

The package creates `cvdnetwork` and starts a systemd unit that brings up the
`cvd-ebr` / `cvd-wbr` bridges with dnsmasq. That service is what replaces the
old per-user sudoers TAP setup — **no sudoers file is installed or needed**.

### 5b. Groups

```bash
sudo usermod -aG kvm,cvdnetwork,render "$USER"
# Apply without logging out (needed for the launch below):
exec su - "$USER"
```

### 5c. The udev rules — this is the fix for the most confusing failure

Give world access to the three virtualisation device nodes. Without the
`vhost-vsock` line, `crosvm` dies instantly with a message that looks
unrelated to permissions:

```text
crosvm E ... exiting with error 1: failed to set up virtual socket device
crosvm E ... 0: failed to open virtual socket device /dev/vhost-vsock
crosvm E ... 1: Permission denied (os error 13)
```

```bash
sudo tee /etc/udev/rules.d/99-kvm4all.rules >/dev/null <<'EOF'
KERNEL=="kvm",         GROUP="kvm", MODE="0666", OPTIONS+="static_node=kvm"
KERNEL=="vhost-vsock", GROUP="kvm", MODE="0666", OPTIONS+="static_node=vhost-vsock"
KERNEL=="vhost-net",   GROUP="kvm", MODE="0666", OPTIONS+="static_node=vhost-net"
EOF

sudo udevadm control --reload-rules
sudo udevadm trigger
ls -la /dev/kvm /dev/vhost-vsock /dev/vhost-net
```

All three must show `crw-rw-rw-`.

:::warning Least-privilege note
`MODE="0666"` makes KVM world-writable, which is fine on a single-user build
box but not on a shared host. On a shared host use `MODE="0660"` and rely on
the `kvm` group — but then you must launch from a shell that has already
picked up the group (see 5d).
:::

### 5d. Neutralize the demo custom-action config

The package ships a demo config that spawns `cuttlefish_example_action_server`
and can surface as a spurious critical-process failure:

```bash
echo '[]' | sudo tee \
  /usr/lib/cuttlefish-common/etc/cvd_custom_action_config/cuttlefish_example_action_config.json
```

## Step 6 — run it

```bash
cd ~/aosp15
source build/envsetup.sh
lunch aosp_cf_x86_64_phone-bp1a-userdebug

# If this shell predates `usermod -aG cvdnetwork`, wrap with sg:
sg cvdnetwork -c "cd $HOME/aosp15 && out/host/linux-x86/bin/launch_cvd \
  --daemon --report_anonymous_usage_stats=n"
```

Or as a helper with start/stop/adb subcommands:

```bash
cat > ~/bin/aosp-cvd <<'EOF'
#!/usr/bin/env bash
set -euo pipefail
: "${AOSP_ROOT:=$HOME/aosp15}"
: "${TARGET:=aosp_cf_x86_64_phone-bp1a-userdebug}"
cd "$AOSP_ROOT"
in_grp() { groups | tr ' ' '\n' | grep -qx cvdnetwork; }
as_cvd() { if in_grp; then "$@"; else sg cvdnetwork -c "$*"; fi; }

case "${1:-start}" in
  start)
    source build/envsetup.sh >/dev/null; lunch "$TARGET" >/dev/null
    as_cvd out/host/linux-x86/bin/launch_cvd --daemon --report_anonymous_usage_stats=n
    ;;
  stop)
    source build/envsetup.sh >/dev/null; lunch "$TARGET" >/dev/null
    as_cvd out/host/linux-x86/bin/stop_cvd
    ;;
  adb) shift; exec adb -s 127.0.0.1:6520 "$@" ;;
  *) echo "usage: $(basename "$0") [start|stop|adb ...]"; exit 1 ;;
esac
EOF
chmod +x ~/bin/aosp-cvd
```

Successful launch output:

```text
Path for instance UDS: /tmp/cf_avd_1000
 Point your browser to https://localhost:8443 to interact with the device.
 Logcat output: ~/cuttlefish/instances/cvd-1/logs/logcat
 Kernel log:    ~/cuttlefish/instances/cvd-1/kernel.log
 Launcher log:  ~/cuttlefish/instances/cvd-1/logs/launcher.log
Virtual device booted successfully
VIRTUAL_DEVICE_BOOT_COMPLETED
```

### Verify and connect

```bash
export PATH="$HOME/aosp15/out/host/linux-x86/bin:$PATH"

adb devices                          # 0.0.0.0:6520  device
adb connect 127.0.0.1:6520
adb -s 127.0.0.1:6520 shell getprop ro.build.version.release   # 15
adb -s 127.0.0.1:6520 shell getprop sys.boot_completed          # 1
adb -s 127.0.0.1:6520 shell getprop ro.hardware                 # cutf_cvm

curl -k -o /dev/null -w '%{http_code}\n' https://localhost:8443 # 200
```

Expected fingerprint on this baseline:

```text
generic/aosp_cf_x86_64_phone/vsoc_x86_64:15/BP1A.250505.005.a53423db/eng.<user>:userdebug/test-keys
```

Stop it:

```bash
~/bin/aosp-cvd stop     # or: out/host/linux-x86/bin/stop_cvd
```

`stop_cvd` prints `Successfully stopped device cvd-1: 0.0.0.0:6520`; ports
6520 and 8443 close and `adb devices` goes empty.

## Gotchas hit on this host

| Symptom | Cause | Fix |
| --- | --- | --- |
| `Invalid lunch combo: <product>-<variant>` | AOSP 15 requires 3 fields | `lunch aosp_cf_x86_64_phone-bp1a-userdebug` |
| `E: Unable to locate package libncurses5` | Removed in 24.04 | Use `libncurses6` |
| Many `Cannot initialize work tree` at end of sync, then "undefined module" build errors | Anonymous endpoint ⇒ lazy blob fetches unauthenticated | Init with the `/a/` manifest URL and rewrite `remote.aosp.url` |
| `fatal: Unable to create '.../index.lock': File exists` | Interrupted checkout | `rm -f .git/index.lock && git checkout -f HEAD` |
| `Failed to set group for path: /tmp/cf_avd_1000, cvdnetwork, Operation not permitted` | Shell's groups predate `usermod` | `sg cvdnetwork -c "…"`, or `exec su - $USER` |
| `crosvm ... failed to open virtual socket device /dev/vhost-vsock: Permission denied` | udev default is `root:kvm 0660` | Add the `vhost-vsock`/`vhost-net` 0666 udev rules (5c) |
| `Build sandboxing disabled due to nsjail error` | nsjail needs kernel features | Harmless; build proceeds |
| `cvd status` says `no devices present` while the VM runs fine | Deb `cvd` tracks only instances it created | Expected — the tree's `launch_cvd` writes `~/cuttlefish/instances/cvd-1/`. Use `adb devices` or `pgrep -f crosvm` |
| `/usr/bin/nvidia-modprobe: not found` in `cuttlefish-host-resources` log | No NVIDIA GPU | Harmless |

## Where things live at runtime

| Path | What |
| --- | --- |
| `~/cuttlefish/instances/cvd-1/` | per-instance disk images, `cuttlefish_config.json` |
| `~/cuttlefish/instances/cvd-1/logs/launcher.log` | `run_cvd` / `crosvm` / `adb_connector` / `webRTC` logs — **first place to look when boot fails** |
| `~/cuttlefish/instances/cvd-1/kernel.log` | guest kernel log |
| `~/cuttlefish/instances/cvd-1/logs/logcat` | guest logcat (stream from `adb logcat` instead for live) |
| `/tmp/cf_avd_1000/` | instance UDS sockets (`internal/crosvm_control.sock`, …) |
| `/tmp/cf_env_1000/` | shared env image / vhost-user sockets |

Disk budget: deleting `~/cuttlefish/instances` forces a clean re-provision on
the next launch (`assemble_cvd` wipes an incompatible overlay automatically).

## Applying this to the qalos products

Same host setup (steps 1–5) with only these differences:

```bash
mkdir -p ~/aosp && cd ~/aosp
repo init -u https://github.com/bramburn/qalos -b main
repo sync -c -j8 --no-tags --no-clone-bundle
../qalos/tools/apply-qalos.sh
. build/envsetup.sh
lunch qalos_emulator-trunk_staging-userdebug   # qalos uses trunk_staging
m -j$(nproc)
```

Notes:

- qalos's release label is `trunk_staging` (what the AOSP 15 default prompt
  shows); this baseline used `bp1a`. Both are valid `-<release>-` segments for
  their respective trees — check `build/release/release_configs/` if unsure.
- `qalos_emulator` targets the **Android emulator (AVD)**, with
  `qalos_cheetah` / `aosp_cf_x86_64_phone` for other form factors. Cuttlefish
  is orthogonal: it will run any AOSP 15 system image, so a
  `qalos_emulator` build can be exercised under Cuttlefish by pointing
  `--product_path` at that target's output directory.
- qalos's `repo sync` guidance in `AGENTS.md` §5.1 (`-j8`) is
  **unauthenticated** AOSP fetching. With `/a/` cookies you can raise it to
  `-j16` safely, as on this baseline.
