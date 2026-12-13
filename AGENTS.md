# qalos — AGENTS.md

> The canonical, machine-readable architecture doc for qalos. Any agent (or
> human) picking up this repo should read this first.
>
> **The human-facing mirror is at <https://bramburn.github.io/qalos/docs/architecture/overview>.**
> If the two ever disagree, this file wins. PRs that change architecture
> MUST update both.

---

## 0. Quick orientation

- **What this is:** an AOSP fork (`android-15.0.0_r1`) for QA Lab use. First target is the x86_64 emulator (`qalos_emulator-trunk_staging-userdebug`); second target is Pixel 7 Pro (`qalos_cheetah-userdebug` / `qalos_cheetah_slim-userdebug`, device tree is AOSP-public `device/google/pantah`, blobs from driver zips — see `device/google/cheetah/README.md`). Two further Pixel 7 Pro variants bundle the `aqa_server` REST/automation daemon: `aqa_cheetah_full-userdebug` and `aqa_cheetah_slim-userdebug` — see [`vendor/aqa/README.md`](vendor/aqa/README.md).

- **Current build mode: local only** (decided 2026-12-13). Builds and runs
 happen on the local Linux box — AOSP is built with `m` and exercised under
 Cuttlefish (`launch_cvd`), no emulator, no cloud. The cloud paths are
 **parked**: the scripts and docs are kept working, but nothing is
 provisioned and no cloud credentials are needed to work on this repo today.
 Do not spin up cloud capacity unless explicitly asked.

- **Four build paths, one active:** Local Linux box (active),
 DigitalOcean droplet (fallback #1, parked), Aliyun ECS (fallback #2,
 parked), GCP Compute Engine (fallback #3, parked).

- **Cloud SSH transport:** All three cloud paths use **native SSH** to talk to the build instance. The GCP path uses Windows OpenSSH (`C:\Windows\System32\OpenSSH\ssh.exe`) on the host because the gcloud SDK hardcodes PuTTY/Plink which fails against modern Linux VMs (see §7.6).

- **Single source of truth for on-host build steps:** `tools/do-build.sh`. Both cloud orchestrators invoke it.

- **Repo:** <https://github.com/bramburn/qalos> · **Docs site:** <https://bramburn.github.io/qalos/> · **License:** MIT (qalos) + Apache 2.0 (AOSP) · **Legal framework:** see [`legal/`](legal/README.md) — the licence covers copying, not use; KYC + audit logging are mandatory for any commercial distribution (see §2.9).

## 1. Folder layout

```text
qalos/
├── AGENTS.md                      ← you are here
├── README.md                      ← public-facing quickstart
├── CONTRIBUTING.md                ← PR workflow, code style, CI
├── CODE_OF_CONDUCT.md
├── BRANCH_PROTECTION.md            ← exact gh api command to apply branch protection
├── LICENSE                        ← MIT for qalos + Apache 2.0 attribution for AOSP
│
├── legal/                         ← LEGAL FRAMEWORK (use restrictions, ToS, KYC, audit, CLA, security)
│   ├── README.md                  ← the index; which doc applies to whom
│   ├── DISCLAIMER.md              ← the umbrella: no warranty, no liability for misuse
│   ├── TERMS_OF_SERVICE.md        ← the binding contract for users
│   ├── ACCEPTABLE_USE_POLICY.md   ← prohibited uses (fraud, scraping, sanctions, etc.)
│   ├── KYC.md                     ← KYC for commercial customers (prebuilt image / hosted / support)
│   ├── AUDIT_LOGGING.md           ← audit-log spec for any commercial fleet
│   ├── CLA.md                     ← Contributor License Agreement
│   └── SECURITY.md                ← vulnerability disclosure policy
│
├── .github/                       ← GitHub-side config
│   ├── CODEOWNERS                 ← review-request routing
│   ├── PULL_REQUEST_TEMPLATE.md
│   ├── ISSUE_TEMPLATE/            ← bug_report.md, feature_request.md
│   └── workflows/
│       ├── build.yml              ← DO build on push/main + manual
│       ├── ci.yml                 ← NEW: static checks (no AOSP)
│       └── deploy-docs.yml        ← NEW: Docusaurus → GitHub Pages
│
├── default.xml                    ← the AOSP manifest; pins android-15.0.0_r1
├── upstream.xml                   ← verbatim copy of AOSP's default.xml
│
├── device/qalos/qalos_emulator/   ← qalos product makefile (branding, build id)
├── device/qalos/qalos_cheetah/    ← qalos Pixel 7 Pro (vanilla) product + board layer
├── device/qalos/qalos_cheetah_slim/ ← same device, stripped package set (~30% faster build)
├── device/google/cheetah/         ← DOCS ANCHOR ONLY — real tree is AOSP-public device/google/pantah (in upstream.xml)
├── device/google/cheetah-kernels/ ← DOCS ANCHOR ONLY — kernel ships via device/google/pantah-kernels/5.10
├── vendor/google/cheetah/         ← DOCS ANCHOR ONLY — blobs go to vendor/google_devices/… (driver zips)
├── vendor/google/raviole/         ← DOCS ANCHOR ONLY — raviole = Pixel 6 (GS101), NOT used by cheetah
│
├── vendor/aqa/                    ← AQA QA-testbed layer: REST/automation daemon + 2 cheetah products
│   ├── aqa_cheetah_full/          ← full AOSP cheetah + aqa_server (one product per directory)
│   ├── aqa_cheetah_slim/          ← slim cheetah + aqa_server (headless phone/SMS QA)
│   ├── server/                    ← aqa_server: C++17 HTTP API + /dev/uinput injector
│   └── scripts/build_ecs.sh       ← build orchestrator (full|slim [+magisk])
│
├── packages/apps/QaLab/           ← first-party qalos app
├── packages/apps/RemoteControlService/ ← framework-level REST service (patched into system_server)
│
├── tools/                         ← WINDOWS ORCHESTRATORS (.ps1) + ON-HOST (.sh) + LLM-DRIVEN DOCS
│   ├── AGENTS.md                  ← one-page index for the tools/ folder
│   ├── apply-qalos.sh             ← on-host: copy qalos content into AOSP tree
│   ├── setup-droplet.sh           ← on-host: install AOSP build deps
│   ├── do-build.sh                ← on-host: the AOSP build (single source of truth)
│   ├── aliyun/                    ← LLM-driven Aliyun build runbook
│   │   ├── AGENTS.md              ← the runbook (next agent reads this)
│   │   ├── aliyun-cli-reference.md← per-command JSON parse + error code table
│   │   ├── build-cost.md          ← per-build + standing cost table
│   │   └── qalos-serve-artifacts.py ← token-gated HTTP server for build artifacts
│   ├── gcp/                       ← LLM-driven GCP build runbook (PROVEN 2026-09-28)
│   │   ├── AGENTS.md              ← the runbook (next agent reads this)
│   │   └── LESSONS.md             ← the traps; READ BEFORE SPENDING MONEY
│   ├── aosp-15-fixes.md           ← the two UPSTREAM AOSP 15 metalava fixes
│   ├── aosp-15-api-notes.md       ← verified AOSP 15 build + frameworks/base API facts
│   ├── doctl-*.ps1                ← DO path (Windows)
│   ├── aliyun-install.ps1         ← Aliyun CLI install (one-time)
│   ├── aliyun-smoke-test.ps1      ← Aliyun smoke test (Phase 2 of the LLM runbook; the LLM does not invoke this)
│   ├── aliyun-setup-base.ps1      ← Aliyun warm-image creation (Phase 3 of the LLM runbook)
│   └── gcp-*.ps1                  ← GCP path (Windows)
├── scripts/                       ← macOS / LINUX ORCHESTRATORS (.sh)
│   ├── aliyun-install.sh
│   ├── aliyun-smoke-test.sh
│   ├── aliyun-setup-base.sh
│   └── lib/
│       ├── aliyun-common.sh       ← aliyon(), get_state(), save_state()
│       └── log.sh                 ← log_info/warn/error/fatal with color
│
├── website/                       ← Docusaurus site (deployed to GitHub Pages)
│   ├── package.json
│   ├── docusaurus.config.js
│   ├── sidebars.js
│   ├── docs/                      ← the human-facing mirror of this file
│   └── src/
│
├── docs/                          ← LEGACY: superseded by website/docs/
│   └── gcp-cost-analysis/         ← KEEP: separate project (icelabz-portal)
│
└── .pi/                           ← ephemeral state (gitignored)
    ├── aliyun-state.json          ← written by aliyun-smoke-test.{ps1,sh}, read by aliyun-* scripts
    └── gcp-state.json             ← written by gcp-setup-base.ps1, read by gcp-build.ps1
```text

## 2. Opinionated architecture — the design rules

These are non-negotiable. If a future change violates one, it should be a deliberate, documented exception in the PR description.

### 2.1 Local first, cloud only when justified

The local Linux box is the primary build path because:

- $0 marginal cost.

- Fast iteration (no instance boot, no SSH round-trip).

- No rate limits or quota ceilings.

Cloud is for clean-room CI and sharing, not for everyday dev. Don't put a 5-minute turnaround on a 3-minute cloud build.

### 2.2 The warm-image pattern

**Never reinstall build dependencies on every run.** Both cloud paths create a "warm" base image once and then launch every subsequent build from that image. The cost of the warm artefact:

- DO snapshot: $0.10/GB/month, ~3-4 GB → ~$0.40/month.

- Aliyun custom image: ~¥1/GB/month at ESSD PL1, ~8-12 GB → **~¥8-12/month** (the previous ¥1/month figure was based on the deprecated snapshot-pricing tier; corrected 2026-09-09 in [`tools/aliyun/build-cost.md`](tools/aliyun/build-cost.md)).

- GCP persistent disk snapshot (pd-ssd): ~$0.10/GB/month, ~8-15 GB → ~$1-1.50/month.

All three are cheaper than one wasted build cycle. The Aliyun
warm image is the most expensive of the three because the
custom-image storage is per-GB rather than per-snapshot; if idle
cost matters, delete the image between builds (re-creating
takes ~10 min).

### 2.3 Four safety nets, no exceptions

Every on-demand build script must guarantee the build instance is destroyed, even on parent process death, hard kill, network loss, or uncaught exception. All three cloud paths (DO, Aliyun, GCP) implement all four:

1. **`trap` for cleanup** in the shell / `try/finally` in PowerShell.

2. **Background watchdog** (nohup'd shell process / `Start-Job`) that force-deletes the instance if the parent dies.

3. **On-host bash watchdog** that calls `shutdown -h now` after `MAX_RUNTIME_MINUTES`. Catches orchestrator-unreachable.

4. **GH Actions `if: always()` cleanup step** (DO path only). Catches GH Actions runner timeouts, runner crash, network partition.

**The worst possible failure mode** is leaving a ¥15/hour build instance running overnight. The safety nets are why that doesn't happen.

### 2.4 Spot/preemptible for compute, never for storage

Both providers offer deep discounts on interruptible instances (DO: spot; Aliyun: `SpotStrategy=SpotAsPriceGo`; GCP: `provisioning-model=SPOT`). Use them for the build instances — a 5-minute spot reclaim mid-build is recoverable (just relaunch from the warm image, `repo sync` resumes from where it left off, and `ccache` survives). GCP Spot VMs have a 30-second preemption notice. Use `--spot-instance-max-run-duration` to cap the maximum runtime.

Don't use spot for the warm image store itself — that's a custom image / snapshot / persistent disk, and if it gets reclaimed you've lost the 30 min of setup work.

### 2.5 Provider is a parameter, not a hard-coded choice

`do-build.sh` is provider-agnostic. The orchestrator (PowerShell for Windows, shell for macOS/Linux) is what knows about DO, Aliyun, or GCP. The cloud primitives differ:

- DO has `droplet create/delete`, `snapshot create`, `compute action`.

- Aliyun has `RunInstances`, `DeleteInstance`, `CreateImage`, `StopInstance`, with VPC/vSwitch/SG/KeyPair as separate resources.

- GCP has `instances create/delete`, `instances stop`, `snapshots create`, managed via `gcloud compute`.

But the **shape** is the same: launch → wait → run on-host script → pull artifacts → destroy. If you ever add a fourth provider (Hetzner? Azure?), the existing scripts are the template.

### 2.6 State is on disk, in the repo

The Aliyun orchestrators read infra state from `.pi/aliyun-state.json`, written by `aliyun-smoke-test.{ps1,sh}`. The GCP orchestrator reads `.pi/gcp-state.json`, written by `gcp-setup-base.ps1`. This makes the scripts idempotent and makes the infra visible to any agent reading the repo. Both files are in `.pi/` (gitignored — see `.gitignore`).

The DO path is stateless because doctl resolves the warm snapshot by name on every run. The Aliyun path is stateful because the VPC/vSwitch/SG/KeyPair aren't discoverable by name in the same convenient way. The GCP path is also stateless — `gcloud compute snapshots list` resolves the snapshot by name on every run, like DO.

### 2.7 Twins: every orchestrator has both a .ps1 and a .sh

For every Windows orchestrator in `tools/`, there is a shell twin in `scripts/` (and vice versa). The two are **deliberate twins**, not "single source of truth with a wrapper": same logic, different syntax. When you change one, change the other. PRs that touch one without the other will be rejected.

Logic that should be in only one place lives in the on-host script (`tools/do-build.sh`), which is already a shell script and runs on Linux/macOS by default.

### 2.8 Long-running builds are LLM-monitored, not script-monitored

AOSP builds take 1-6 hours. The orchestrator script (`.ps1` / `.sh`) is **synchronous** and only lives as long as the process that invoked it. A bare script invocation in CI, a scheduled task, or a different agent without `mavis` tools would create a cron it can't manage.

The convention: the **LLM** (mavis) sets up the monitor cron, NOT the script. After the orchestrator reports `instance created: qalos-build-...`, the driving LLM should call `mavis cron create --schedule "*/10 * * * *" --cron_name "qalos-build-<instanceName>" --prompt "<watchdog prompt>" --session '{"mode":"sessionId","sessionId":"<this-session-id>"}'`.

The script stays focused on what it does well (create / run / cleanup). The LLM stays focused on what it does well (cross-session state, cron lifecycle, smart decisions, artifact download via HTTP). Both pieces have explicit fallbacks: the script works without the LLM (just no monitor), and the LLM works without the script (manually re-runs and reads the same prompts).

This rule applies to all three cloud paths: gcp / aliyun / DO.

**As of 2026-09-09 the Aliyun path is fully LLM-driven.** The
`tools/aliyun-build.ps1` and `scripts/aliyun-build.sh` orchestrators
were **removed** (mavis-trash) on 2026-09-09 — they had three
known bugs (B-1: `$ddidx` typo in the wait loop; B-2: missing
`$sgId`/`$vswId` load from the state file; B-3: blocking on
SSH for 1-6 hours, the same shape that bit the GCP path on
2026-09-04). The replacement is the LLM-driven runbook at
[`tools/aliyun/AGENTS.md`](tools/aliyun/AGENTS.md), where the
agent calls `aliyun ecs ...` directly via Bash, starts the
build as a detached `systemd-run` unit, and sets up the
`mavis cron` in the same turn. The smoke test and setup-base
scripts (which don't have the SSH-blocking bug) remain on
disk for users who prefer scripts. See
[`tools/AGENTS.md`](tools/AGENTS.md) for the index.

### 2.9 The legal framework is non-negotiable

Used for QA testing, it is benign. Used for fake-account creation,
ad fraud, credential stuffing, or bulk scraping, it is harmful and
may be illegal.

The legal framework in [`legal/`](legal/README.md) is the project's only
defence against the second case — the source is public, the build
is reproducible, and there is no technical "fuse" that prevents
misuse. The framework therefore imposes **mandatory** process
controls (KYC, audit logging) on any commercial distribution, and
**explicit** use restrictions (the AUP) on every user.

**Non-negotiables:**

1. **KYC is mandatory for commercial distribution.** Anyone who
   receives a prebuilt image, hosted service, or commercial
   support goes through the KYC process in [`legal/KYC.md`](legal/KYC.md).
   No exceptions. The alternative is the project becoming an
   attractive nuisance for fraud.

2. **Audit logging is mandatory for any commercial fleet.** The
   spec in [`legal/AUDIT_LOGGING.md`](legal/AUDIT_LOGGING.md) is
   the minimum; the `RemoteControlService` in
   `packages/apps/RemoteControlService/` is intended to implement
   the event-capture part natively. A device that runs a prebuilt
   image in a commercial context MUST keep an audit log.

3. **The AUP cannot be relaxed by a PR.** The list in
   [`legal/ACCEPTABLE_USE_POLICY.md`](legal/ACCEPTABLE_USE_POLICY.md)
   is the floor. Adding a new permitted use requires a documented
   PR that explicitly addresses the new use case against the
   framework principles (fraud risk, regulator exposure, audit-log
   sufficiency).

4. **Contributors accept the CLA.** The CLA in [`legal/CLA.md`](legal/CLA.md)
   is accepted by conduct (submitting a PR). The CLA is the
   project's only defence against an IP-claim from a third party
   about a contribution.

5. **Material changes to the legal framework require a release
   note.** A change to a legal document is a breaking change for
   users who have accepted the prior version. PRs that change a
   legal document MUST add a release-note entry and, for
   commercial customers, MUST trigger a direct-notice workflow.

6. **The legal framework is DRAFT.** Every document in `legal/`
   carries a "DRAFT — not legal advice" banner. None of it has
   been reviewed by a solicitor. A PR that moves any of the
   documents out of DRAFT status MUST include a confirmation from
   a solicitor (or a link to a PR that adds such a confirmation
   to the project record).

**Trigger to escalate the legal framework:** if a regulatory
development (UK Online Safety Act, EU AI Act, US state-level bot
disclosure, a court ruling on open-source liability) materially
changes the risk profile of the project, the framework must be
reviewed and updated, and the update must be communicated to all
known commercial customers.

### 2.10 Parallel subagent patterns

For A/B comparisons (e.g. `effort="on"` vs `effort="off"`) or fan-out research,
use the skill at [`tools/subagent-parallel.md`](tools/subagent-parallel.md).
Verified 2026-09-23 with `minimax/MiniMax-M3`:

- Both agents fired simultaneously, identical prompts → convergent facts on MyInsta.

- `effort="on"` slightly more structured; `effort="off"` marginally faster.

- See the skill file for the exact `task()` call patterns and parameter table.

### 2.11 Two REST control planes — keep them consistent or collapse them

A qalos image built from a tree that ran `tools/apply-qalos.sh` can end up
with **two** HTTP APIs for the same job:

| | `RemoteControlService` | `aqa_server` |
| --- | --- | --- |
| Lives in | `system_server` (Java) | init service, `user root` (C++) |
| Path | `packages/apps/RemoteControlService/` | `vendor/aqa/server/` |
| Port | 9000 | 8080 |
| Shipped in | **every** product (patched into `frameworks/base`) | only `aqa_cheetah_full` / `aqa_cheetah_slim` |
| Audit | native event capture (§2.9) | logcat tag `aqa_audit` |

They **must not drift**. Both read the same bearer token
(`/data/local/tmp/qalos_token`), both trust loopback and require `Bearer` off
box, and both return the `{code,message,field}` error envelope. If you add an
endpoint or change an error shape in one, change the other.

This duplication is a known, deliberate open item — it is *not* the intended
end state. Collapsing to a single plane is deferred because removing either
service changes the audit-log story in `legal/AGENTS.md` §2.9, which is a
legal-framework change and needs a release note (§2.9.5). Until then: do not
add a third API, and do not weaken the auth on either one.

### 2.12 The Pixel 7 Pro (cheetah) build workflow is settled — follow it, don't re-derive it

The cheetah build on GCP was taken from 0 images to a verified,
delivered image set for **$4.36** on 2026-09-28. Every step is written
down. A future agent **reads the runbook and executes it**; it does not
re-derive the approach, and it does not fix AOSP from memory.

| Doc | Read it when |
| --- | --- |
| [`tools/gcp/AGENTS.md`](tools/gcp/AGENTS.md) | Running a cheetah build on GCP. The workflow: instance shape, the `systemd-run` unit pattern, `repo sync -j8` + the 1423-project integrity gate, the kernel stand-in, the four mandatory in-image verification checks, delivery, teardown. |
| [`tools/gcp/LESSONS.md`](tools/gcp/LESSONS.md) | **Before spending any money.** The traps that actually cost time and money, with symptom → root cause → fix. |
| [`tools/aosp-15-api-notes.md`](tools/aosp-15-api-notes.md) | Before writing any AOSP/framework patch. Verified AOSP 15 facts. |
| [`tools/aosp-15-fixes.md`](tools/aosp-15-fixes.md) | The two *upstream* AOSP 15 metalava issues that fail the preflight. Applied automatically by `fix-aosp-15-issues.sh`. |
| [`packages/apps/RemoteControlService/REBASE.md`](packages/apps/RemoteControlService/REBASE.md) | Rebasing the patch set. Includes the 0002/0005/0007/0008/0010 permission-gate chain. |

**The five rules that matter, condensed. Each one is there because the
opposite was done and it cost real time or money:**

1. **Never trust `m` exit 0.** On 2026-09-11 a build exited 0 and shipped
   images byte-identical to stock Pixel_8 Android 35, because
   `apply-qalos.sh` never landed. Verify the overlay *inside*
   `system.img` (`strings -a system.img | grep -c 'com/qalos/remotectl'`
   must be > 0) before calling any build good.

2. **Never stage a compressed tree to a build host.** Let the host
   `repo sync` itself: 179 GB in ~32 min direct, versus 95+ min to
   compress 33 GB of the same tree on a spinning disk, because 84 GB of
   it is `.repo/project-objects` and already zlib-compressed at 1.011:1.

3. **Never destroy the build host on a build failure.** It holds the
   179 GB sync (32 min, ~$0.30). A failure is diagnose → patch →
   relaunch; an incremental ninja run over a warm tree is ~37 min versus
   98 min cold. Teardown happens only after the images are delivered
   **and** byte-verified on every destination.

4. **Read the tree before fixing AOSP.** Five fixes written from memory
   (`c3-highmem-32`, `release_config_map.textproto`, a read-only
   `TARGET_RELEASE` pin, a 3-argument `lunch`, `LocalServices.get`) all
   had to be walked back. Quote the file and line you based it on.

5. **A patch's "already applied" is a claim, not a fact.** Patch 0005
   reported success on every run while its idempotency regex
   (`[\s\S]*?` spanning a 9,000-line manifest) matched an unrelated
   `@hide` comment — and the build died at 98% on the exact gate that
   patch exists to satisfy. When a build fails on something a patch
   claims to handle, grep the tree for the real marker.

**Open blocker for real hardware.** The build produces no `vendor.img`
and no `super.img` (blob-less, 6.4 MB vendor staging, 47 generic AOSP
files, no Google blobs). A stock Pixel 7 Pro uses virtual-A/B dynamic
partitions, so these standalone images are **not** flashable to it as
they stand. Resolve the partition-layout question before attempting a
flash — see [`tools/gcp/LESSONS.md`](tools/gcp/LESSONS.md) §8, and use
`qalos_emulator-userdebug` as the fast path in the meantime.

## 3. CI: what runs on every PR

The CI workflow at `.github/workflows/ci.yml` runs **static checks only**. AOSP builds are NOT run on GitHub Actions — they take 2-6 hours and would burn the free tier in a single build. AOSP builds happen locally or on the cloud fallbacks (user's own resources, not GH Actions minutes).

Six required status checks (must all pass for merge):

| Check | Tool | Scope |
| --- | --- | --- |
| `lint-powershell` | PSScriptAnalyzer | `tools/*.ps1` |
| `lint-shell` | shellcheck | `tools/*.sh`, `scripts/**/*.sh` |
| `lint-markdown` | markdownlint-cli | `**/*.md`, `**/*.mdx` |
| `secret-scan` | gitleaks | whole repo (full history) |
| `link-check` | lychee | `**/*.md` |
| `validate-manifest` | python + lxml | `default.xml`, `upstream.xml` |

To run the same checks locally, see [CONTRIBUTING.md](CONTRIBUTING.md) §"Run the local CI checks before pushing" or the CI section of the docs site.

## 4. Branch protection

`main` is protected: no PR can merge without an approved review. The exact rules (require-approvals=1, dismiss-stale-reviews, require-code-owner-reviews, linear-history, the six required status checks, etc.) are documented in [BRANCH_PROTECTION.md](BRANCH_PROTECTION.md) along with the `gh api` command to apply them. This is a GitHub-side setting; nothing in the repo enforces it directly.

## 5. Workflows

> **Status (2026-12-13): local builds only.** §5.1 (local build) and §5.1.1
> (Cuttlefish) are the live flows. §5.2–§5.4 (DigitalOcean, Aliyun, GCP) are
> **parked** — kept maintained as fallbacks, but nothing is provisioned and
> no cloud credentials are required to work on this repo today. Treat the
> cloud sections as reference for when we deliberately re-enable them, not as
> instructions to follow now.

### 5.1 Local build (main flow)

```bash
sudo apt-get install -y --no-install-recommends \
    git gnupg flex bison gperf build-essential zip curl zlib1g-dev \
    gcc-multilib g++-multilib libc6-dev-i386 lib32ncurses5-dev x11proto-core-dev \
    libx11-dev lib32z1-dev libgl1-mesa-dev libxml2-utils xsltproc unzip m4 bc \
    openjdk-17-jdk-headless python3 python3-pip rsync ccache jq
sudo curl -fsSL https://storage.googleapis.com/git-repo-downloads/repo \
    -o /usr/local/bin/repo && sudo chmod +x /usr/local/bin/repo
git config --global user.email "you@example.com" && git config --global user.name "Your Name"

mkdir -p ~/aosp && cd ~/aosp
repo init -u https://github.com/bramburn/qalos -b main
# Use lower concurrency for `repo sync` than for the AOSP build: the git
# fetches hit `android.googlesource.com` which has per-IP rate limits, and
# running 16 parallel git fetch processes gets RESOURCE_EXHAUSTED / HTTP 429
# errors on a few of the ~1500 repos. -j8 finishes in roughly the same wall
# time (downloads are bandwidth-bound, not CPU-bound). On the cloud paths
# this is handled by `do-build.sh` (REPO_SYNC_JOBS=8 default with 3 retries
# and exponential backoff, falls back to -j1 --fail-fast on persistent failure).
repo sync -c -j8 --no-tags --no-clone-bundle
../qalos/tools/apply-qalos.sh
. build/envsetup.sh
lunch qalos_emulator-trunk_staging-userdebug
m -j$(nproc)
```

Full walkthrough: <https://bramburn.github.io/qalos/docs/getting-started/local-build/>

### 5.1.1 Cuttlefish on the local box (verified 2026-12-13)

AOSP 15's cuttlefish target was built **and booted** end-to-end on a bare-metal
Ubuntu 24.04 box (32 cores / 60 GB / AMD SVM, 916 GB NVMe). Full page:
<https://bramburn.github.io/qalos/docs/getting-started/cuttlefish-local/>

Verified baseline: `android15-qpr2-release` (`BUILD_ID=BP1A.250505.005`),
`lunch aosp_cf_x86_64_phone-bp1a-userdebug`, `m -j24` -> **2 h 15 m**,
`VIRTUAL_DEVICE_BOOT_COMPLETED`, `adb -s 127.0.0.1:6520 shell` works,
`https://localhost:8443` -> HTTP 200, `sys.boot_completed=1`,
`ro.hardware=cutf_cvm`.

Four rules that save a day of debugging:

1. **Fetch AOSP through the `/a/` authenticated endpoint.** With
 `--partial-clone --clone-filter=blob:none`, blobs are fetched lazily long
 after `repo sync` reports success. On the anonymous endpoint the Gerrit
 cookies are ignored, so those lazy fetches hit rate limits and fail
 silently: you get a burst of `Cannot initialize work tree` errors while
 `repo sync` still **exits 0**, leaving projects with a valid `HEAD` but an
 **empty working tree**. The build then fails with bogus "depends on
 undefined module" errors (`libphonenumber-platform`,
 `libopenscreen-discovery`, ...). Fix: init with
 `-u https://android.googlesource.com/a/platform/manifest`, rewrite
 `remote.aosp.url` on projects already on disk, re-sync. See the docs page.

2. **`lunch` takes three fields on AOSP 15**: `<product>-<release>-<variant>`.
 `qalos_emulator-trunk_staging-userdebug`, never the 2-field form. The
 release segment is a flag-release label (`trunk_staging`, `bp1a`,
 `aosp_current`, ...), not a build id — `ls build/release/release_configs/`
 enumerates what your tree accepts.

3. **Install the cuttlefish debs for scaffolding only.** `cuttlefish-base` /
 `cuttlefish-user` from
 `us-apt.pkg.dev/projects/android-cuttlefish-artifacts` give you the
 `cvdnetwork` group, udev rules, the `cvd` CLI, and
 `cuttlefish-host-resources.service` (which creates and NATs the
 `cvd-ebr` / `cvd-wbr` bridges — that is what replaces the old per-user
 sudoers TAP setup; no sudoers file is installed or needed). Do **not** run
 the `launch_cvd` / `run_cvd` / `assemble_cvd` they install under
 `/usr/lib/cuttlefish-common/bin/` — run the ones your build produced in
 `out/host/linux-x86/bin/`, which are matched to your images by
 construction. (This is why the verified baseline sits on an **Android 15**
 branch at all: `android17-qpr2-release` replaced those binaries with stubs
 that print `Migrated executable ... go/cf-host-tool-mixing`, so a
 `launch_cvd` from an Android 17 tree cannot work.)

4. **`/dev/vhost-vsock` must be world-readable.** Default is `root:kvm 0660`;
 without a udev rule `crosvm` dies with `failed to open virtual socket device
 /dev/vhost-vsock: Permission denied`, which reads like a VM bug but is a
 permissions bug. Add `MODE="0666"` rules for `kvm`, `vhost-vsock` and
 `vhost-net` in `/etc/udev/rules.d/99-kvm4all.rules`, then
 `udevadm control --reload-rules && udevadm trigger`.

Launch (wrap in `sg cvdnetwork` if the shell predates `usermod -aG`):

```bash
cd ~/aosp15
source build/envsetup.sh
lunch aosp_cf_x86_64_phone-bp1a-userdebug
sg cvdnetwork -c "cd $HOME/aosp15 && out/host/linux-x86/bin/launch_cvd \
  --daemon --report_anonymous_usage_stats=n"
```

Then `adb connect 127.0.0.1:6520` / `adb -s 127.0.0.1:6520 shell`, or
<https://localhost:8443> for the WebRTC UI. Stop with
`out/host/linux-x86/bin/stop_cvd`.

`cvd status` from the deb reports `no devices present` even while the device
is running: it only tracks instances `cvd` itself created. Use `adb devices`
or `pgrep -f crosvm` instead.

Cuttlefish is image-agnostic — the same host setup runs a `qalos_emulator`
build by pointing `--product_path` at that target's `out` directory. Only the
`lunch` combo and product output path differ.

### 5.2 DigitalOcean fallback (existing)

```powershell
.\tools\doctl-install.ps1
$env:DO_API_TOKEN = '<read+write token>'
.\tools\doctl-setup-base.ps1              # one-time: warm snapshot
.\tools\doctl-build.ps1                  # on-demand build
```text
GH Actions: `.github/workflows/build.yml` triggers on push to `main`, manual dispatch, or weekly Sunday 03:00 UTC smoke build.

### 5.3 Aliyun fallback

**As of 2026-09-09, the Aliyun path is LLM-driven, not script-driven.**
The LLM agent reads [`tools/aliyun/AGENTS.md`](tools/aliyun/AGENTS.md) and
calls the Aliyun CLI directly via the Bash tool. The PS1 build
script (`tools/aliyun-build.ps1`) and its `.sh` twin
(`scripts/aliyun-build.sh`) were **removed** on 2026-09-09 — they
had three known bugs (B-1, B-2, B-3) that blocked first-run use
and a control flow that could delete a healthy build if the SSH
connection dropped. The smoke test and setup-base scripts
remain on disk for users who prefer scripts (they don't have
the SSH-blocking bug).

> **🚨 READ [`tools/aliyun/LESSONS.md`](tools/aliyun/LESSONS.md) FIRST.**
> The 2026-09-10 build series burned ~¥20 across 5 failed attempts
> because we didn't know: (1) Aliyun `cn-hangzhou` ECS is on a
> closed network and cannot reach any AOSP mirror (TUNA, USTC,
> Aliyun itself are all blocked or fake), (2) transfer speed from
> any source to the Aliyun ECS is 2-3 MB/s, and (3) AOSP 15 needs
> `g7a.16xlarge` (256 GB RAM), not `g7a.2xlarge` (32 GB). LESSONS.md
> documents the decision tree for the next attempt and the
> `do-build.sh` fixes that are still valid.

The one-time install is the same:

```powershell
.\tools\aliyun-install.ps1
aliyun configure
```

Then the LLM reads [`tools/aliyun/AGENTS.md`](tools/aliyun/AGENTS.md) and
runs the four phases (smoke test → warm image → sync+preflight
→ full build). Each phase is a sequence of `aliyun ecs ...`
Bash invocations; the LLM also sets up a `mavis cron` that owns
teardown. The build artifacts are downloaded over HTTP (via
`curl` or a browser) using the token-gated URL the systemd
unit's `ExecStartPost=` writes — see the runbook's
"Downloading artifacts" section.

**Per-build state file** — the LLM-driven Phase 4 flow maintains
`D:\qalos\.pi\aliyun-build-state.json` (schema
`qalos://aliyun-build-state/v1`, documented in
[`tools/aliyun/AGENTS.md`](tools/aliyun/AGENTS.md) §"Per-build state
file"). Separate from the INFRA state file
(`.pi/aliyun-state.json`); the build file tracks one attempt
(status, instance, SSH, artifact URL, mavis cron ID, decisions,
state transitions, recovery actions). The mavis cron and any
follow-up agent read it. Do not delete it until the instance is
`torn_down`; archive it under a timestamped name if you want to
keep the build history.

The remaining PS1-driven flow (kept for users who prefer scripts
for the smoke test and warm image only):

```powershell
.\tools\aliyun-smoke-test.ps1            # one-time: bootstrap VPC/SG/KeyPair
.\tools\aliyun-setup-base.ps1 -InstanceType ecs.u1-c1m8.2xlarge
```text

The actual build is LLM-driven only; the removed
`aliyun-build.ps1` is not replaced by a script.

### 5.4 Aliyun fallback (macOS / Linux — .sh twins)

The macOS/Linux `.sh` twins of `aliyun-install.sh`,
`aliyun-smoke-test.sh`, and `aliyun-setup-base.sh` remain on
disk for users who prefer scripts. The `.sh` twin of the build
script (`scripts/aliyun-build.sh`) was **removed** alongside
its `.ps1` sibling on 2026-09-09 — the build is LLM-driven only.

```bash
./scripts/aliyun-install.sh
aliyun configure
./scripts/aliyun-smoke-test.sh
./scripts/aliyun-setup-base.sh --instance-type ecs.u1-c1m8.2xlarge
# build: LLM reads tools/aliyun/AGENTS.md and calls aliyun ecs ... directly
```text

### 5.4.1 Aliyun account identity & known blockages (added 2026-09-11)

**Verified working identity (do NOT confuse with the local Ubuntu username):**

| Item | Value |
| --- | --- |
| Account ID | `<redacted — see user-private config>` |
| RAM user (full FQN) | `<redacted — see user-private config>` |
| Display name | `aliyun-cli-user` |
| AccessKey ID | `<redacted — see ~/.bashrc on macmini2024>` |
| AccessKey Secret | (in `~/.bashrc` on `macmini2024`, AKA `192.168.0.46`, and in `~/.aliyun/config.json`) |
| Default region | `cn-guangzhou` |

**Stored on `macmini2024`** in `~/.bashrc` and `~/.profile`:

```bash
export ALIYUN_RAM_USER="<redacted — see ~/.bashrc on macmini2024>"
export ALIYUN_ACCOUNT_ID="<redacted — see ~/.bashrc on macmini2024>"
```

These are exported as non-interactive env vars so any agent that lands on the Mac Mini can immediately grant or check this user's permissions in the Aliyun console (https://ram.console.aliyun.com/users/aliyun-cli-user/identity).

**Windows-side `aliyun configure list` shows a different AK (`...ZGd`).** That AK belongs to a different sub-user. Do not use it for qalos work — use the BH8 AK from `~/.bashrc` on `macmini2024` or from the user's private AccessKey.csv (not committed).

### 5.4.2 OSS public endpoint blocked: platform-wide policy for accounts activated after 2025-03-20 (2026-09-25 definitive)

**Symptom** (this Aliyun account, observed 2026-09-11 and 2026-09-25):

```text
Error: operation error PutObject: Error returned by Service.
Http Status Code: 400.
Error Code: PublicEndpointForbidden.
Message: Not allowed using the OSS public endpoint , please use CNAME instead.
EC: 0048-00000401 (for PUT/LIST).
```

Bucket management (`mb`, `stat`, `get-acl`) works fine. `ossutil cp` and `ossutil ls` against any prefix fail with this error.

**Root cause** (confirmed 2026-09-25 via OSS console popup when selecting "Accelerated Domain Name" for upload):

> "If you activate OSS after March 20, 2025, you will not be able to send
> data-related API requests to a **bucket in the Chinese mainland** by
> using its default public OSS domain name (BucketName.oss-cn-Region.aliyuncs.com),
> **regardless of whether you are using the OSS console, tools, or SDKs**.
> To perform these API operations, please use a **custom domain name that
> has completed ICP filing**."

**What this means in plain terms:**

- This is a **platform-wide Aliyun policy**, not a RAM-user permission issue
  or an account-specific block. It applies to every Aliyun account activated
  after 2025-03-20.

- The block covers **every Chinese-mainland bucket** (cn-hangzhou, cn-shanghai,
  cn-beijing, cn-shenzhen, cn-guangzhou, cn-chengdu, etc.) on the affected
  account. Non-mainland buckets (`cn-hongkong`, `ap-southeast-1`, `us-west-1`,
  etc.) are **not** blocked.

- The block covers **both the public endpoint and the accelerate endpoint**
  — the Aliyun console popup appears when you select "Accelerated Domain
  Name" for upload, explicitly warning that the default accelerate endpoint
  (which uses `BucketName.oss-cn-Region.aliyuncs.com` underneath) is also
  blocked.

- The block covers **all clients**: console GUI, ossutil, aliyun CLI, all
  SDKs, REST API. No client-side bypass exists.

- The only documented workaround is to **CNAME a custom domain** (with
  ICP filing — a Chinese government filing process that takes weeks and
  requires a Chinese entity). Impractical for a UK-based individual.

**Region exemption table (verified 2026-09-25):**

| Region | In Chinese mainland? | Public endpoint | Accelerate endpoint |
| --- | --- | --- | --- |
| `cn-hangzhou`, `cn-shanghai`, `cn-beijing`, `cn-shenzhen`, `cn-guangzhou`, `cn-chengdu`, ... | Yes | ❌ blocked | ❌ blocked |
| `cn-hongkong` | No (SAR — treated as outside mainland for OSS policy) | ✅ works | ✅ works (16 MiB/s verified) |
| `ap-southeast-1`, `us-west-1`, etc. | No | ✅ works | ✅ works |

**Implication for qalos AOSP builds — HK relay (§5.4.5) is the canonical path:**

The only viable OSS staging region is **cn-hongkong** (HK is treated as
outside the Chinese mainland for OSS policy purposes, even though the
bucket code is `cn-hongkong`). Direct Mac-Mini→Chinese-mainland-bucket
upload is impossible without ICP-filed CNAME setup. The HK relay
pattern (§5.4.5) is not a workaround for an outage — it's the **canonical
and only proven path on this account**. Use it for every build.

**Verified 2026-09-25:**

- HK public endpoint (9.4 MiB/s, 35 GB → ~60 min) — §5.4.5 baseline

- HK accelerate endpoint (16.073 MiB/s, 35 GB → ~37 min) — §5.4.7
  optimization, drop-in (change the endpoint flag, keep everything else)

- HK internal endpoint (109 MiB/s, intra-HK) — used by the HK ECS
  receiver to pull source out of the bucket after upload

- HK → GZ CreateImage + CopyImage: free, 10-30 min

- **End-to-end HK relay wall time: ~2.5-3.5 hours** (proven 2026-09-11)

- With §5.4.7 acceleration on the first leg: ~2-3 hours

**AOSP git mirror connectivity from Chinese-mainland ECS (verified 2026-09-10
and 2026-09-25):** tested from both `cn-hangzhou-j` (g7a.2xlarge) and
`cn-chengdu-b` (u1-c1m2.large Spot, fresh Spot instance, 47.108.105.16).
Both regions behave identically — the throttling is account/network-wide,
not region-specific.

| Mirror | DNS resolves | smart-HTTP probe | sustained git clone @ --depth=1 |
| --- | --- | --- | --- |
| `mirrors.ustc.edu.cn/aosp/...` | ✅ (IPv6 2001:da8:d800:95::110) | ✅ 200 in 0.16s | 5 KB/s (chengdu), throttled (hangzhou) |
| `aosp.tuna.tsinghua.edu.cn/...` | ✅ (IPv6 2402:f000:1:400::2) | ✅ 200 in 0.16s | 18-22 KB/s (chengdu), throttled (hangzhou) |
| `mirrors.aliyun.com/aosp/...` | ✅ (IPv4 111.123.55.6) | ❌ **404 — fake mirror** | n/a (only the marketing page returns 200) |
| `mirrors.cloud.tencent.com/aosp/...` | ✅ (IPv6 2408:...) | ❌ **404 — fake mirror** | n/a |
| `mirrors.huaweicloud.com/aosp/...` | ✅ (IPv4) | ❌ **404 — no git** | n/a |
| `android.googlesource.com/...` | ✅ (IPv4 173.194.43.82) | ❌ **000 (TCP blocked, 15s timeout)** | unreachable |

**Practical throughput from cn-chengdu** (verified 2026-09-25, fresh Spot
instance, 60-second timeout windows):

- `external/selinux` (37 MB): USTC 7.2 s = **5 KB/s**, TUNA 1.9 s = **18 KB/s**

- `system/sepolicy` (30 MB): USTC 9.5 s = **3 KB/s**, TUNA 1.3 s = **22 KB/s**

- `frameworks/base` (~1.2 GB at --depth=1): **timed out at 60 s** (clone never finished — extrapolated throughput < 5 KB/s sustained)

**Chengdu verdict: same throttling profile as cn-hangzhou.** TUNA is ~2-4× faster than USTC for actual data transfer (not the smart-HTTP probe), but both are in single-digit KB/s for sustained transfer. A 100 GB AOSP source tree at 22 KB/s = 52 days; at 5 KB/s = 231 days. **Neither region is usable for `repo sync` of a full AOSP tree.** The HK relay pattern (§5.4.5) — UK home box → HK OSS public endpoint (9.4 MiB/s proven) → HK ECS receiver → CreateImage + CopyImage to GZ — is still ~100× faster than any direct mainland sync.

**For future AOSP probes on a different cn- region:** don't waste the
time and money. The throttling is consistent across at least cn-hangzhou
and cn-chengdu, and the only working mirrors are USTC + TUNA at single-digit
KB/s. The Aliyun, Tencent, and Huawei "mirrors" are all fake (404 on
the git endpoints). android.googlesource.com is TCP-blocked from both
regions.

**Workaround proven 2026-09-11** (still valid, still the only path):
skip OSS as the staging layer for the China-mainland target entirely
and upload directly from `macmini2024` (UK) to a small ECS receiver
in `cn-guangzhou` over SSH. Concrete recipe:

1. Create the receiver ECS (Ubuntu 24.04, `ecs.u1-c1m2.large` is fine, public IP required):

   ```bash
   aliyun ecs RunInstances --RegionId cn-guangzhou \
     --ImageId ubuntu_24_04_x64_20G_alibase_<YYYYMMDD>.vhd \
     --InstanceType ecs.u1-c1m2.large \
     --VSwitchId vsw-7xvvy64syomut0vdu6iin \
     --SecurityGroupId sg-7xv0xvsywi6cm82ea65c \
     --KeyPairName qalos-aosp-key-ed25519 \
     --InstanceChargeType PostPaid \
     --InternetChargeType PayByTraffic --InternetMaxBandwidthOut 100 \
     --SystemDisk.Category cloud_essd --SystemDisk.Size 40
   ```

2. Resize the system disk to ≥300 GB **while stopped** (online resize fails for this image; need `StopInstance` → `ResizeDisk` → `StartInstance`), then SSH in and run `growpart /dev/vda 3 && resize2fs /dev/vda3`.

3. SSH the receiver from `macmini2024`, install `p7zip-full`.

4. Upload via rsync (resumable):

   ```bash
   rsync -av --progress --partial --inplace \
     -e 'ssh -i ~/.ssh/id_ed25519_qalos -o StrictHostKeyChecking=no -o ServerAliveInterval=30' \
     ~/aosp_volumes/ root@<ECS_IP>:/aosp/
   ```

Expected wall time for 34 GB: 2–10 hours depending on UK home upstream.

**Better workaround proven 2026-09-11** (now also blocked at the data-op
level — see §5.4.4): upload to a cn-hongkong bucket via public or
accelerate endpoint (HK is exempt from the policy above), then transfer
the source from HK to the GZ ECS via the HK receiver ECS + CreateImage

- CopyImage pattern. See §5.4.5 for the full recipe. With §5.4.7
verified, the first-leg upload uses the accelerate endpoint
(`oss-accelerate.aliyuncs.com`) for a 1.58× speedup.

### 5.4.4 UK → cn-guangzhou SSH is DPI-throttled (2026-09-11, added after the §5.4.2 recipe failed)

**Do NOT trust the 2-10 hour estimate above.** On 2026-09-11 the actual measured throughput was ~1-12 KB/s — a 64-minute rsync transferred only 5.3 MB of 100 MB (~1.4 KB/s avg), and a 5 MB scp test hung past the 120s timeout. At that rate, 34 GB would take 281 days.

**Symptoms:**

- TCP handshake to cn-guangzhou ECS port 22: ✅ fast (0.26s)

- SSH auth / key exchange: ✅ works

- Bulk data on port 22: ❌ ~1-12 KB/s sustained, parallel streams don't help

**Diagnosis:** Looks like GFW DPI throttling per-flow SSH data once it detects a sustained large transfer. The throttle is per-connection, not total bandwidth — running 4 parallel rsyncs didn't increase throughput.

**Workaround that actually works:** don't use port 22 / SSH for the bulk hop. Upload from UK to a non-throttled HTTPS intermediate (Cloudflare R2, Backblaze B2, AWS S3, GitHub Releases — anything on port 443) which is typically unthrottled. Then download from the intermediate to the cn-guangzhou ECS either from inside cn-hongkong (free, fast) or by relaying through an HK VPS. Total wall time drops from "unusable" to ~3-4 hours.

**Verification step before committing to a transfer:** always run a 5 MB scp speed test first. If throughput is <100 KB/s, abort and pick a different path — don't waste hours hoping it'll improve.

**Long-term fix:** ask Aliyun support to either (a) lift the public-endpoint block on the account, or (b) document the CNAME record they want us to use. Until then, the direct-ECS path above is the only one that works.

### 5.4.3 RAM user state traps (2026-09-11)

Two distinct failure modes both look like permission problems but need different fixes:

1. **`UserDisable` (HTTP 403, code `0003-00000801`) on `CreateBucket`** — the RAM user has policies attached but is **Disabled**. Fix: go to https://ram.console.aliyun.com/users/aliyun-cli-user/identity and click **Enable User**. (The "User Status" field is NOT in the Authentication sub-tab — it's on the user detail page Basic Information section or the Users list kebab menu.)

2. **`AccessDenied` (HTTP 403, code `Unauthorized`) on `ListBuckets` or other OSS ops** — the user is enabled but has no policy. Fix: attach the system policy `AliyunOSSFullAccess` to the user.

If you can `ossutil ls` (returns `Bucket Number is: 0`) but `ossutil mb` fails with `UserDisable`, you are in case (1), not case (2).

### 5.4.5 HK OSS relay pattern: the primary path (2026-09-11; verified 2026-09-25)

> **Status (2026-09-25):** **§5.4.5 is the primary, canonical path
> for shipping AOSP source to a `cn-guangzhou` build VM.** This is not
> a workaround — it is THE proven path on this Aliyun account. The
> §5.4.7 transfer-acceleration investigation (2026-09-25) and the
> chengdu probe (2026-09-25, §5.4.2) both confirmed that no
> Chinese-mainland bucket (cn-guangzhou, cn-chengdu, etc.) can serve
> data ops for this account, and no mainland ECS can sync AOSP at
> usable speed (3-22 KB/s sustained). The only viable path is:
> UK home → HK OSS (public or accelerate) → HK ECS receiver →
> CreateImage → CopyImage → cn-guangzhou build VM. **Use this section
> for the next build.**
>
> **Apply §5.4.7 (HK accelerate) as a 1.58× speedup of the §5.4.5 first-leg
> upload** (Mac-Mini→HK-OSS): change the endpoint from
> `oss-cn-hongkong.aliyuncs.com` to `oss-accelerate.aliyuncs.com`. Everything
> else in §5.4.5 stays the same. See §5.4.8 for the verified speedup
> numbers. Per user decision 2026-09-25, do NOT tear down the
> `qalos-aosp-hk` bucket, the HK receiver ECS pattern, or the
> `qalos-aosp-base-v1` custom image — they're cheap insurance
> (¥10–20/month) against an accelerate outage.

The §5.4.2 recipe (direct SSH from UK to cn-guangzhou) does NOT
work in practice — see §5.4.4. The §5.4.4 generic workaround
(any HTTPS intermediate, then download from HK) was refined on
2026-09-11 into a concrete, end-to-end working pattern. This
section is the recipe.

**Topology:**

```text
macmini2024 (UK, 192.168.0.46)
       │  ossutil cp via oss-cn-hongkong.aliyuncs.com (port 443)
       │  9.4 MiB/s avg, 60 min for 35.5 GB
       ▼
┌─────────────────────────────────────┐
│  HK OSS bucket qalos-aosp-hk        │
│  cn-hongkong (endpoint public OK)   │
└─────────────────────────────────────┘
       │  ossutil cp via oss-cn-hongkong-internal.aliyuncs.com
       │  109 MiB/s, 5 min for 35.5 GB  (intra-region, free)
       ▼
┌─────────────────────────────────────┐
│  HK ECS i-j6c13vpnkuq5dwj92rvc      │
│  cn-hongkong-d, 47.238.148.200      │
│  ecs.u1-c1m2.large, 300 GB disk     │
└─────────────────────────────────────┘
       │  cat aosp.zst.* | zstd -d | tar -xf -
       │  Extracts 35 GB → 127 GB AOSP source (~40-75 min on 2 vCPU)
       ▼
       StopInstance → CreateImage (custom image m-xxx in cn-hongkong)
       → CopyImage --DestinationRegionId cn-guangzhou (image m-yyy in cn-guangzhou)
       → RunInstances from m-yyy with ecs.u1-c1m8.2xlarge or larger
```

**Why this works:**

1. **HK's public OSS endpoint is not blocked** like cn-guangzhou's.
   This Aliyun account can `ossutil cp` to `oss-cn-hongkong.aliyuncs.com`
   without hitting `PublicEndpointForbidden`. (cn-guangzhou's public
   endpoint is blocked at the account level — see §5.4.2.)

2. **HK internal OSS endpoint is free and 5× faster** than the public
   one. Using `oss-cn-hongkong-internal.aliyuncs.com` from inside
   HK is on Aliyun's internal backbone — no internet egress charge,
   100+ MB/s for parallel multipart downloads.

3. **HK OSS → HK ECS download is intra-region, no DPI**, no SSH
   port-22 throttling, no public-endpoint block. 35.5 GB lands
   in 5 minutes.

4. **HK ECS can run `do-build.sh`** — same way as cn-guangzhou would,
   but you don't have to ship the source tree from UK to cn-hangzhou
   over a 1 KB/s throttled SSH pipe. You build the image in HK
   and then `CopyImage` it to cn-guangzhou for the production build.

**Concrete commands (verified end-to-end 2026-09-11):**

```bash
# One-time: create HK infra (VPC, VSwitch, SG, KeyPair, OSS bucket).
# State is in .pi/aliyun-state.json after aliyun-smoke-test.{ps1,sh}.
# HK specifics: cn-hongkong-d zone, qalos-aosp-hk bucket.

# Upload (Mac Mini → HK OSS public endpoint).
# 35.5 GB, 339 files, ~60 min at 9.4 MiB/s avg.
ossutil cp -r --jobs 8 --update ~/aosp_volumes/ \
    oss://qalos-aosp-hk/aosp-source/ \
    --endpoint oss-cn-hongkong.aliyuncs.com

# Download (HK OSS internal endpoint → HK ECS).
# 35.5 GB, 339 files, ~5 min at 110 MiB/s.
# Must run from inside the HK ECS:
ossutil cp -r --jobs 8 --update oss://qalos-aosp-hk/aosp-source/ \
    /aosp/ \
    --endpoint oss-cn-hongkong-internal.aliyuncs.com

# Extract (on HK ECS). See §7.10 for why this is three phases, not one pipe.
cat /aosp/aosp.zst.* > /aosp/aosp.tar       # Phase 1: ~12 min on 2 vCPU
zstd -d /aosp/aosp.tar -o /aosp/aosp.tar.raw   # Phase 2: ~30-60 min
tar -xf /aosp/aosp.tar.raw -C /aosp-extracted/ # Phase 3: ~5-10 min

# Snapshot the extracted source.
aliyun ecs StopInstance --RegionId cn-hongkong --InstanceId i-j6c13vpnkuq5dwj92rvc
aliyun ecs CreateImage --RegionId cn-hongkong \
    --InstanceId i-j6c13vpnkuq5dwj92rvc \
    --ImageName qalos-aosp-base-v1 \
    --Description "AOSP 15.0.0_r1 source tree, ready for build"

# Copy the image to cn-guangzhou for the production build VM.
aliyun ecs CopyImage --RegionId cn-hongkong \
    --ImageId m-xxxxxxxxx \
    --DestinationRegionId cn-guangzhou \
    --DestinationImageName qalos-aosp-base-v1

# Launch the build VM from the copied image.
aliyun ecs RunInstances --RegionId cn-guangzhou \
    --ImageId m-yyyyyyyyy \
    --InstanceType ecs.u1-c1m8.2xlarge \
    --InstanceChargeType PostPaid --SpotStrategy SpotAsPriceGo \
    --VSwitchId vsw-7xvvy64syomut0vdu6iin \
    --SecurityGroupId sg-7xv0xvsywi6cm82ea65c \
    --KeyPairName qalos-aosp-key-ed25519 \
    --SystemDisk.Category cloud_essd --SystemDisk.Size 500
```

**Timing summary (measured 2026-09-11):**

| Phase | Throughput | Wall time for 35.5 GB → 127 GB |
| --- | --- | --- |
| Mac Mini → HK OSS (public) | 9.4 MiB/s | 60 min |
| HK OSS → HK ECS (internal) | 109 MiB/s | 5 min |
| HK ECS: cat 339 volumes | ~50 MB/s | 12 min |
| HK ECS: zstd decompress | single-threaded | 30–60 min |
| HK ECS: tar extract | disk-bound | 5–10 min |
| CreateImage + CopyImage | Aliyun API | 10–30 min |
| **Total** | | **~2.5–3.5 hours** |

### 5.4.6 Why HK over Singapore (cost & speed, 2026-09-11)

The user explicitly asked for HK over Singapore because HK
is cheaper. Per-instance spot prices on
`ecs.u1-c1m2.large` (the small receiver ECS):

| Region | Spot price (USD/hr) | Notes |
| --- | --- | --- |
| cn-hongkong | ~$0.015 | Cheapest; egress to cn-guangzhou is free |
| ap-southeast-1 (Singapore) | ~$0.020 | 30% more |
| cn-guangzhou | n/a | public OSS endpoint blocked at account level |
| cn-shanghai | ~$0.015 | Could work but no proven recipe |

For the small HK ECS that runs for ~2 hours during extraction,
the difference is $0.015 × 2 vs $0.020 × 2 = $0.01. The real
saving is on the `CopyImage` transfer (intra-region is free,
inter-region is ~¥0.08/GB) and the fact that HK's public OSS
endpoint isn't blocked.

**Don't assume Singapore would be a drop-in substitute.** The
public-endpoint block in §5.4.2 is documented for cn-guangzhou;
ap-southeast-1's public endpoint behavior on this account is
**not** verified. Before switching, run a 5 MB `ossutil cp` test
from `macmini2024` first.

### 5.4.7 OSS Transfer Acceleration: UK → cn-guangzhou direct upload (2026-09-19)

OSS Transfer Acceleration routes requests through Alibaba Cloud's global
access points and internal backbone network, bypassing the public internet
for the long-haul leg. Reference:
<https://www.alibabacloud.com/help/en/oss/user-guide/transfer-acceleration>

**Key facts:**

| Item | Value |
| --- | --- |
| Acceleration endpoint | `oss-accelerate.aliyuncs.com` (general, all regions) |
| Alternative endpoint | `oss-accelerate-overseas.aliyuncs.com` — for custom-domain CNAMEs without ICP filing. Not used by us; ossutil uses the general endpoint. |
| Bucket-level setting | Enable in OSS console → Bucket Settings → Transfer Acceleration |
| Propagation delay | ~30 minutes after enabling before it takes effect globally |
| Cost | Enable is free; accelerated traffic fees apply on top of egress (see billing FAQ) |
| Endpoint rule | Set endpoint to `oss-accelerate.aliyuncs.com` only — **do NOT prefix with bucket name** (i.e. NOT `<bucket>.oss-accelerate.aliyuncs.com`) |

**Why this matters for qalos:** The §5.4.5 HK relay works (9.4 MiB/s Mac Mini → HK,
109 MiB/s HK-OSS → HK-ECS), but it's three hops. Transfer acceleration on
the cn-hongkong edge delivers 1.58× speedup on the upload leg (verified
2026-09-25, 16.073 MiB/s vs 10.158 MiB/s — see §5.4.8). The cn-guangzhou
accelerate endpoint is **blocked** at the account level by the same §5.4.2
rule that blocks the cn-guangzhou public endpoint, so the "skip HK relay
entirely" vision does not work for this account. §5.4.7 is now an
**optimization to §5.4.5** — change the §5.4.5 first-leg endpoint from
`oss-cn-hongkong.aliyuncs.com` to `oss-accelerate.aliyuncs.com` to save
~21 min on a 35 GB upload.

**Status (2026-09-25):** §5.4.7 is **not** the primary path (the GZ accelerate
endpoint is blocked). §5.4.5 stays as the primary path for cn-guangzhou builds.
§5.4.7 is an optimization that slots into §5.4.5's first leg (the Mac-Mini→HK
upload). Per user decision 2026-09-25, do NOT tear down the HK OSS bucket or
the HK receiver ECS pattern; they're cheap insurance (¥10–20/month) against
an accelerate outage.

**One-time bucket enable (run once per bucket):**

```bash
# In OSS console: Buckets → qalos-aosp-hk → Bucket Settings → Transfer Acceleration → toggle ON.
# Or via aliyun CLI if the API supports it.
# Wait ~30 min for global propagation before testing.
```

**Upload command with acceleration (replaces §5.4.5 step "Mac Mini → HK OSS public endpoint"):**

```bash
# UK Mac Mini → cn-guangzhou bucket via acceleration endpoint (single hop).
# For buckets in cn-guangzhou (e.g. qalos-aosp-hk if copied there):
ossutil cp -r --jobs 8 --update ~/aosp_volumes/ \
    oss://qalos-aosp-gz/aosp-source/ \
    --endpoint oss-accelerate.aliyuncs.com

# For the HK bucket (still useful as an intermediate):
# The HK bucket's public endpoint (oss-cn-hongkong.aliyuncs.com) is not blocked
# and already gets 9.4 MiB/s; acceleration adds overhead for short hops.
# Only use oss-accelerate.aliyuncs.com if the HK public endpoint is also blocked.
```

**Speed expectation:** Aliyun's documented case (Hangzhou bucket, Tokyo downloader)
showed ~2.3× speedup (8.7 → 20.2 MiB/s) via the acceleration endpoint vs public.
For UK → cn-guangzhou the improvement is likely larger since the public internet
path is longer and more congested. Actual speed depends on ISP quality and
cross-border conditions at the time.

**Endpoint fallback (required):** Transfer acceleration can return HTTP 502/504
during path switching on long transfers. The fallback chain is:

1. **Accelerate with retry.** `ossutil cp --update` plus built-in multipart
   retry handles 502/504 path-switch blips on its own; no extra flags needed.

2. **If accelerate is persistently blocked** (propagation not complete,
   `PublicEndpointForbidden` from the accelerate endpoint, or path-switch
   storm): fall back to the **three-hop HK relay at §5.4.5**. Do NOT fall
   back to `oss-cn-guangzhou.aliyuncs.com` — that public endpoint returns
   `PublicEndpointForbidden` at the account level (§5.4.2). Going
   accelerate → public → HK-relay is the right order; accelerate → public
   is not a valid intermediate step.

```bash
# Step 1: try accelerate (with ossutil's built-in multipart retry).
ossutil cp -r --jobs 8 --update ~/aosp_volumes/ \
    oss://qalos-aosp-gz/aosp-source/ \
    --endpoint oss-accelerate.aliyuncs.com

# Step 2: only if Step 1 fails persistently — switch to the HK relay at §5.4.5.
# This requires the qalos-aosp-hk bucket and the HK receiver ECS to still exist.
```

**Limitations:**

- Supports HTTP/HTTPS only (RTMP etc. not supported — not an issue for our use).

- ~30 min propagation delay after enabling; do not test immediately.

- **Access logs may show HTTPS even when the client used HTTP** — the internal
  hop between the Aliyun access point and your bucket is encrypted. Don't
  mistake this for a misconfiguration when reading the OSS access log.

- If the cn-guangzhou public endpoint is blocked at the account level
  (`PublicEndpointForbidden` on `oss-cn-guangzhou.aliyuncs.com`), the
  acceleration endpoint (`oss-accelerate.aliyuncs.com`) routes through
  Alibaba Cloud's internal network and **may bypass the block** — test this
  before relying solely on accelerate. The §5.4.5 HK relay is the documented
  fallback (see "Endpoint fallback" above).

- Accelerated traffic fees are billed separately from standard egress;
  monitor the first few runs via the OSS console. When using the acceleration
  endpoint, **both** accelerated-traffic fees AND public-internet-outbound
  fees apply — the accelerate endpoint is the more expensive of the two
  (see §5.4.6 for the HK-relay cost comparison).

  - **Billable item code for our case:** `AccO2MIn` (accelerated upload
    from a client outside the Chinese mainland to a bucket in the Chinese
    mainland). For artifact download from the build VM (UK → Guangzhou
    bucket), the code is `AccO2MOut`. Reference:
    <https://www.alibabacloud.com/help/en/oss/transfer-acceleration-fees>
    (last updated 2026-09-07, reviewed 2026-09-25).

  - **Actual per-GB rates** are on the OSS pricing page, not in the
    billing-rule doc: <https://www.alibabacloud.com/product/oss/pricing>.
    Fill the cost row below from there once we have a number.

  - **Resource plan available:** the `M2O / O2M` plan covers both our
    upload and download directions and is cheaper per-GB than pay-as-you-go
    if we exceed ~1 build/month. Not worth it for one-off builds.

- **CDN + accelerate** (not used by qalos today): point CDN origins at
  `oss-accelerate.aliyuncs.com` for cache-miss origin pulls. Useful when
  qalos ships prebuilt images via CDN in the future.

**Verification test before committing:**

Run this from `macmini2024` (UK home, the only source we have for the
DPI-throttled leg). The orchestrator (this Windows host) reaches
macmini2024 over LAN SSH — see **§7.11** for the always-on connection
recipe (`~/.ssh/id_ed25519_qalos`, `BatchMode=yes`, user `bramburn`,
no password). Requires `qalos-aosp-gz` (or any Guangzhou bucket) to
already exist with Transfer Acceleration enabled and ≥30 min propagation
elapsed. The HK bucket `qalos-aosp-hk` should also be tested as a control:

```bash
# Step 0: create a 5 MB test file.
dd if=/dev/urandom of=/tmp/qalos-accel-test-5mb.bin bs=1M count=5 status=none

# Step 1: accelerate endpoint → Guangzhou bucket (the production target).
time ossutil cp /tmp/qalos-accel-test-5mb.bin \
    oss://qalos-aosp-gz/test.bin \
    --endpoint oss-accelerate.aliyuncs.com

# Step 2: public endpoint → Guangzhou bucket (expected to fail with PublicEndpointForbidden).
time ossutil cp /tmp/qalos-accel-test-5mb.bin \
    oss://qalos-aosp-gz/test.bin \
    --endpoint oss-cn-guangzhou.aliyuncs.com

# Step 3: accelerate endpoint → HK bucket (control — HK public already works at 9.4 MiB/s).
time ossutil cp /tmp/qalos-accel-test-5mb.bin \
    oss://qalos-aosp-hk/test.bin \
    --endpoint oss-accelerate.aliyuncs.com

# Step 4: public endpoint → HK bucket (control — known-working baseline).
time ossutil cp /tmp/qalos-accel-test-5mb.bin \
    oss://qalos-aosp-hk/test.bin \
    --endpoint oss-cn-hongkong.aliyuncs.com
```

**Decision rule:**

- If Step 1 (Guangzhou accelerate) succeeds AND is ≥2× the §5.4.5 Mac-Mini→HK
  baseline of 9.4 MiB/s, promote §5.4.7 to primary and demote §5.4.5 to
  "documented fallback" (already done 2026-09-25).

- If Step 1 fails with `PublicEndpointForbidden`, accelerate does not bypass
  the account-level block — keep §5.4.5 as primary.

- If Step 1 succeeds but is slower than 9.4 MiB/s, accelerate works but HK
  public is still faster for this path — keep §5.4.5 as primary and treat
  §5.4.7 as a "block-bypass" option for if/when §5.4.5 also breaks.

**End-to-end timing comparison (placeholder — fill in after Step 1 runs):**

| Phase | §5.4.5 (HK relay, proven) | §5.4.7 (accelerate, pending) |
| --- | --- | --- |
| Mac Mini → first bucket | 9.4 MiB/s → HK OSS (60 min) | TBD MiB/s → Guangzhou bucket (TBD min) |
| Bucket → ECS | 109 MiB/s HK-internal (5 min) | 109 MiB/s Guangzhou-internal (5 min, same intra-region speed) |
| HK receiver ECS | required (~¥0.03 + 1 hour) | not needed (skip) |
| CreateImage + CopyImage | 10–30 min | n/a (no HK image) |
| Extraction on build VM | 40–75 min | 40–75 min (same disk-bound work) |
| **Total before `m -j$(nproc)`** | **~2.5–3.5 hours** | **TBD (~1.5–2 hours expected)** |

Cost row to add after we have the per-GB accelerated-traffic fee for
cn-guangzhou. Source: <https://www.alibabacloud.com/help/en/oss/transfer-acceleration-fees>.

**2026-09-25 preflight result (probe only — TA not yet enabled):**

- Both `qalos-aosp-gz` (cn-guangzhou) and `qalos-aosp-hk` (cn-hongkong)
  were created via the BH8 AK from `macmini2024`. They did not exist
  under this AK before; the §5.4.5 build series either used the
  Windows-side ZGd AK or the buckets were torn down during cleanup.

- 5 MB `ossutil cp` via `--endpoint oss-accelerate.aliyuncs.com`
  reached Aliyun and returned a structured error:
  `OSS Transfer Acceleration is not configured on this bucket` (HTTP 400,
  `InvalidRequest`). This confirms the accelerate endpoint is
  **reachable from the UK** — the request hit Aliyun's edge, not a
  network failure — and TA just needs to be toggled in the OSS console.

- **Next action:** enable Transfer Acceleration on both buckets via
  <https://oss.console.alibabacloud.com/bucket> (Bucket Settings →
  Transfer Acceleration → toggle ON), wait ≥30 min for global
  propagation, then re-run Steps 1–4 above.

**2026-09-25 verification run (5 MB sample, full 4-step test):**

Run via SSH from this Windows orchestrator host to `macmini2024` —
see **§7.11** for the connection recipe. Test script:
`/tmp/qalos-accel-test.sh` on macmini2024 (5 MB random file,
`/usr/bin/time` for wall/CPU/mem stats).

| Step | Endpoint | Bucket | TA enabled? | Result | Wall time | Throughput |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | `oss-accelerate.aliyuncs.com` | qalos-aosp-gz | No | `InvalidRequest: OSS Transfer Acceleration is not configured on this bucket` (HTTP 400) | 0.32 s | n/a |
| 2 | `oss-cn-guangzhou.aliyuncs.com` | qalos-aosp-gz | No | `PublicEndpointForbidden` (HTTP 400, EC `0048-00000401`) — §5.4.2 confirmed still in effect | 1.46 s | n/a |
| 3 | `oss-accelerate.aliyuncs.com` | qalos-aosp-hk | No | Same as Step 1 — TA not configured | 0.23 s | n/a |
| 4 | `oss-cn-hongkong.aliyuncs.com` | qalos-aosp-hk | n/a | ✅ **Success: avg 1.878 MiB/s** | 2.67 s | 1.878 MiB/s |

**⚠️ Step 4 throughput concern:** the §5.4.5 documented baseline for the
same Mac-Mini→HK path was **9.4 MiB/s** (averaged over 35 GB / 60 min),
but a 5 MB sample here clocked only **1.878 MiB/s** — a 5× regression.
Two possible explanations:

1. **Sample size too small.** A 5 MB upload has high per-request overhead
   (TCP + TLS handshake, OSS request setup, auth, multipart initiation).
   The 9.4 MiB/s number was averaged over ~8 hours of streaming.
   A 100 MB sample would amortise that overhead.

2. **Network conditions have changed** since 2026-09-11 — UK ISP
   upstream, Aliyun's HK edge, or cross-border congestion can all
   vary hour-to-hour.

**Decision rule is unchanged.** Re-run the 4-step test once TA is
enabled on both buckets AND with a larger sample (e.g. 100 MB) to
get a representative Step 4 baseline. If Step 4 with 100 MB is closer
to 9.4 MiB/s, the §5.4.5 fallback assumption holds and Step 1 (after
TA enable) needs to beat that.

**2026-09-25 second run (TA now enabled, mixed results, cron-triggered):**

TA was toggled ON in the OSS console for both buckets at ~13:00 GMT.
Re-ran the 4-step test ~25 min later (well within the 30-min propagation
window). Results:

| Step | Endpoint | Bucket | Sample | Result | Wall | Throughput |
| --- | --- | --- | --- | --- | --- | --- |
| TA state probe | (both) | (both) | — | ✅ Both `TransferAcceleration: Enabled` | — | — |
| 1 | `oss-accelerate.aliyuncs.com` | qalos-aosp-gz | 5 MB | ❌ `InvalidRequest: not configured` (TA enabled at bucket level but accelerate endpoint not yet globally routed) | 0.24 s | n/a |
| 2 | `oss-cn-guangzhou.aliyuncs.com` | qalos-aosp-gz | 5 MB | ❌ `PublicEndpointForbidden` (§5.4.2 still in effect) | 1.47 s | n/a |
| 3 | `oss-accelerate.aliyuncs.com` | qalos-aosp-hk | 5 MB | ✅ Success | 2.93 s | **1.711 MiB/s** |
| 4 | `oss-cn-hongkong.aliyuncs.com` | qalos-aosp-hk | 5 MB | ⚠️ Skipped (ossutil overwrite prompt — script bug; same dest filename as Step 3) | 0.85 s | 0 B/s |
| 4b | `oss-cn-hongkong.aliyuncs.com` | qalos-aosp-hk | 100 MB | ✅ Success | 9.85 s | **10.158 MiB/s** |
| 5 | `oss-accelerate.aliyuncs.com` | qalos-aosp-hk | 100 MB | ✅ Success (apples-to-apples vs Step 4b) | 6.22 s | **16.073 MiB/s** |

**Apples-to-apples result on the HK path: accelerate is 1.58× faster
than public (16.073 vs 10.158 MiB/s for the same 100 MB sample, same
source machine, same source region).** This confirms the accelerate
feature delivers real speedup — at least on the cn-hongkong edge.

**Per-step decision-rule application:**

- **Step 1 (GZ accelerate) FAILED** despite TA being enabled at the
  bucket level. The accelerate endpoint returned `InvalidRequest: not
  configured` — distinct from §5.4.2's `PublicEndpointForbidden`. This
  is consistent with Aliyun's "~30 min global propagation" warning:
  the bucket config is Enabled, but the accelerate endpoint routing
  for cn-guangzhou isn't there yet. Per the cron prompt rule, waiting
  10 more min and re-running once.

- **Step 5 (HK accelerate @100 MB = 16.073 MiB/s) > Step 4b (HK public
  @100 MB = 10.158 MiB/s)** → the §5.4.7 promotion criterion
  (accelerate beats public) is met **for the cn-hongkong path**.
  Whether the same speedup applies to the cn-guangzhou path (our
  actual production target) is the unanswered question.

**For 35 GB uploaded from `macmini2024` (UK):**

| Path | Throughput | Wall time | Saving vs §5.4.5 |
| --- | --- | --- | --- |
| §5.4.5 (HK public, proven 2026-09-11) | 9.4 MiB/s | ~60 min | baseline |
| §5.4.5 (HK public, current 2026-09-25 @100MB) | 10.158 MiB/s | ~58 min | -2 min (faster now) |
| §5.4.7 (HK accelerate, current 2026-09-25 @100MB) | 16.073 MiB/s | **~37 min** | **-23 min vs current §5.4.5** |

If §5.4.7 (GZ accelerate) delivers the same ~16 MiB/s once propagation
completes, the wall-time saving on the 35 GB upload leg alone is ~21
min vs current §5.4.5. Adding the saved HK receiver ECS + CreateImage

- CopyImage steps (10-30 min total), the §5.4.7 path saves roughly
**30-50 min** before the build even starts.

**Retry scheduled:** cron `qalos-accel-retry` will run in ~10 min,
focused on Step 1 (GZ accelerate). See §7.11 SSH recipe.

**Reference:** the full Aliyun doc this section is built from is at
<https://www.alibabacloud.com/help/en/oss/user-guide/transfer-acceleration>.
Last reviewed 2026-09-25 against the page revision dated Mar 20, 2026.

### 5.4.8 Verified finding — HK accelerate is 1.58× faster; everything in mainland-China is blocked at the OSS policy level (2026-09-25)

> **Headline:** OSS Transfer Acceleration delivers a measurable speedup
> on the UK → cn-hongkong path (verified end-to-end with a 100 MB
> apples-to-apples test on 2026-09-25). Every Chinese-mainland bucket
> (GZ, CD, etc.) is blocked at the **OSS platform policy level** (not
> RAM-policy, not console-bypassable) on accounts activated after
> 2025-03-20. Both the public endpoint AND the accelerate endpoint are
> blocked, for **all clients** (console, ossutil, SDKs). HK is exempt
> because `cn-hongkong` is treated as outside the Chinese mainland for
> OSS policy purposes (despite the `cn-` prefix). The §5.4.7 "skip HK
> relay entirely" vision is permanently dead for this account. §5.4.5
> stays primary.

**Numbers (verified 2026-09-25, same source machine, same source
region, same 100 MB random-data sample, single connection):**

| Path | Endpoint | Throughput | Wall time for 100 MB | Extrapolated 35 GB | Status |
| --- | --- | --- | --- | --- | --- |
| HK public baseline | `oss-cn-hongkong.aliyuncs.com` | **10.158 MiB/s** | 9.85 s | ~58 min | ✅ working |
| HK accelerate | `oss-accelerate.aliyuncs.com` | **16.073 MiB/s** | 6.22 s | **~37 min** | ✅ working — **1.58× speedup** |
| GZ accelerate | `oss-accelerate.aliyuncs.com` | n/a | n/a | n/a | ❌ `PublicEndpointForbidden` (HTTP 400, EC `0048-00000401`) — §5.4.2 platform policy |
| GZ public | `oss-cn-guangzhou.aliyuncs.com` | n/a | n/a | n/a | ❌ `PublicEndpointForbidden` (HTTP 400, EC `0048-00000401`) — §5.4.2 |
| CD public | `oss-cn-chengdu.aliyuncs.com` | n/a | n/a | n/a | ❌ `PublicEndpointForbidden` (HTTP 400, EC `0048-00000401`) — §5.4.2 |
| CD accelerate (untested after TA enable) | `oss-accelerate.aliyuncs.com` | n/a | n/a | n/a | ⚠️ `InvalidRequest: not configured` — but per the OSS console popup (2026-09-25), once TA + propagation complete, would be ❌ `PublicEndpointForbidden` — §5.4.2 |
| Bucket create (any region) | — | — | — | — | ✅ works (block is selective on data ops only) |

**Definitive root cause (confirmed 2026-09-25 via OSS console popup):**

> "If you activate OSS after March 20, 2025, you will not be able to
> send data-related API requests to a **bucket in the Chinese mainland**
> by using its default public OSS domain name
> (BucketName.oss-cn-Region.aliyuncs.com), **regardless of whether you
> are using the OSS console, tools, or SDKs**. To perform these API
> operations, please use a **custom domain name that has completed
> ICP filing**."

This is a **platform-wide Aliyun policy**, not a RAM-user permission
issue. The block covers every Chinese-mainland bucket on accounts
activated after 2025-03-20. Non-mainland buckets (`cn-hongkong`,
`ap-southeast-1`, `us-west-1`, etc.) are exempt. Both the public and
accelerate endpoints are blocked. All clients (console, ossutil, SDKs)
are blocked. The only documented workaround is **CNAME + ICP filing**,
impractical for a UK-based individual.

**Block pattern clarified (after OSS console popup):**

| Block target | Mainland (GZ, CD, etc.) | HK | Other non-mainland |
| --- | --- | --- | --- |
| Public endpoint (PutObject) | ❌ blocked (platform policy) | ✅ works | ✅ works |
| Accelerate endpoint (PutObject) | ❌ blocked (platform policy) | ✅ works (16 MiB/s) | ✅ works |
| Bucket creation (`mb`) | ✅ works | ✅ works | ✅ works |

**What this means for §5.4.7's role (current):**

§5.4.7 (OSS Transfer Acceleration) **cannot bypass the §5.4.2 block
for any Chinese-mainland bucket**. The §5.4.7 "skip HK relay entirely"
vision is permanently dead for this account. What §5.4.7 IS good for:

- **Optimization to §5.4.5** (slot into the first leg): use
  `oss-accelerate.aliyuncs.com` instead of `oss-cn-hongkong.aliyuncs.com`
  for the Mac-Mini→HK-OSS upload. Saves ~21 min on a 35 GB upload
  (16.073 vs 10.158 MiB/s, 1.58× speedup). Verified working.

**Updated §5.4.5 flow with §5.4.7 acceleration (verified, apply this):**

```bash
# Mac Mini → HK OSS (was §5.4.5's Step 1, now ~37 min instead of ~58 min)
ossutil cp -r --jobs 8 --update ~/aosp_volumes/ \
    oss://qalos-aosp-hk/aosp-source/ \
    --endpoint oss-accelerate.aliyuncs.com   # NEW: accelerate endpoint

# HK OSS → HK ECS via internal endpoint (unchanged)
ossutil cp -r --jobs 8 --update \
    oss://qalos-aosp-hk/aosp-source/ \
    /aosp/ \
    --endpoint oss-cn-hongkong-internal.aliyuncs.com

# Extract on HK ECS, CreateImage, CopyImage to GZ (unchanged)
# ... rest of §5.4.5 verbatim
```

**Decision (final):**

- §5.4.5 stays as the **primary path** for cn-guangzhou builds.

- §5.4.7 (HK accelerate) is **an optimization to §5.4.5** —
  apply it by changing the §5.4.5 first-leg endpoint from
  `oss-cn-hongkong.aliyuncs.com` to `oss-accelerate.aliyuncs.com`.

- GZ, CD, and all other Chinese-mainland buckets are blocked at the
  OSS platform policy level. No workaround short of ICP-filed CNAME.

- HK infra stays provisioned per the 2026-09-25 user decision
  (cheap insurance, ¥10–20/month).

**Lessons learned:**

1. **Sample-size lesson for ossutil benchmarks:** 5 MB samples are
   overhead-dominated. Use ≥100 MB for any throughput number that's
   going into a doc or comparison.

2. **The §5.4.2 block is a platform policy, not a misconfiguration.**
   When you see `PublicEndpointForbidden` on Chinese-mainland buckets,
   check the OSS console upload UI for the explicit policy popup
   before chasing RAM-user or firewall rabbit holes.

3. **HK is the OSS policy mainland/non-mainland boundary**, not the
   `cn-` prefix. `cn-hongkong` is outside the mainland for OSS policy
   purposes — the only viable target on a post-2025-03-20 Aliyun
   account without ICP filing.

4. **Bucket creation works even when data ops are blocked** — the
   policy is selective on data ops only.

**Cost note:** Transfer Acceleration adds a separate billable item
on top of standard egress. The billable code for UK → cn-guangzhou
upload is `AccO2MIn`; for the artifact download (UK ← cn-guangzhou)
it's `AccO2MOut`. Per-GB rates are on the OSS Pricing page, not in
the billing-rules doc. Reference:
<https://www.alibabacloud.com/help/en/oss/transfer-acceleration-fees>
(last updated 2026-09-07).

**2026-09-25 cleanup:** `qalos-aosp-cd` (chengdu bucket) was
**deleted** on user decision 2026-09-25. The user is pursuing ICP
filing as the long-term path to lift the §5.4.2 platform-policy
block on Chinese-mainland buckets (the only documented workaround
per the OSS console popup). Until ICP lands, mainland buckets are
blocked at the policy level — keeping the chengdu bucket around
served no purpose and cost ~¥1/month. The HK bucket
(`qalos-aosp-hk`) stays provisioned per the established fallback
policy. Current bucket inventory under BH8 AK
(`LTAI5tC9qUFDa6FWKT5hzBH8`):

- `qalos-aosp-hk` (cn-hongkong) — §5.4.5 / §5.4.7 primary

- `qalos-aosp-gz` (cn-guangzhou) — present but unusable until ICP

**ICP filing — what to expect when the user pursues it:**

- ICP is the Chinese government's Internet Content Provider registration
  for any domain hosting content in mainland China. Without ICP, the
  custom domain can be CNAMEd to `oss-cn-<region>.aliyuncs.com` but
  the registrar will reject the resolution.

- Practical path for a UK-based individual: partner with a Chinese
  entity that holds an ICP licence, OR use Aliyun's
  "ICP-filing-as-a-service" partner list. Lead time is typically
  2-6 weeks for a first-time filing.

- Once ICP lands on a custom domain (e.g.
  `qalos.oss-cn-guangzhou.example.com` CNAMed to
  `qalos-aosp-gz.oss-cn-guangzhou.aliyuncs.com`), the
  `PublicEndpointForbidden` block lifts for that custom domain and
  the `qalos-aosp-gz` bucket becomes usable for direct uploads from
  the UK. The `qalos-aosp-hk` bucket can then be either repurposed
  or kept as documented fallback.

- This is a multi-week project with a non-trivial cost (filing fees

  - ongoing ICP licence renewal + domain registration). Worth doing
  only if the §5.4.5 HK-relay pattern becomes a sustained bottleneck
  (i.e. multiple AOSP builds per month for several months). For
  occasional builds, §5.4.5 + §5.4.7 (HK accelerate) is cheaper
  and faster.

### 5.4.9 Clean AOSP source snapshot in cn-guangzhou (added 2026-09-14)

After build attempt 11 succeeded for the build itself but failed at the
Windows emulator boot step (see recent commit history), the cn-guangzhou
ECS that had been carrying the AOSP source tree was **released** and
replaced by a self-contained snapshot of the cleaned source tree. This
is the unit of restoration for any future Aliyun build that needs the
exact AOSP source captured on 2026-09-14.

**What is in the snapshot (cn-guangzhou, snapshot id
`s-7xv3yfag0rlyz5dgvu43`, custom image id `m-7xv7h5qzkbvbrw7qmcty`):**

| Item | Size | Notes |
|---|---|---|
| Cleaned AOSP source (`/aosp-extracted/aosp`) | ~98 GB | `out/`, `out.stale.*/`, `.repo/project-objects/` removed. Source tree + prebuilts intact. |
| Compressed source (`/aosp-source-20260914.tar.gz`) | 35 GB | `tar.gz` of the cleaned source, `.repo` excluded. Extracts back to the same tree. |
| Source disk | 500 GB ESSD PL1 | The original system disk that held the build attempt. |

**What was thrown away** (intentionally — these are regen-on-build):

- `out/` (93 GB active build output)
- `out.stale.*` (~50 GB of older failed builds)
- `.repo/project-objects/` (30 GB of git fetch cache, re-downloaded by `repo sync`)
- The instance itself (`i-7xvdd8coriz1err9ykr6`) — was Stopped + KeepCharging,
  now released so we don't pay ~¥250/month for a parked 500 GB ESSD.

**Why a snapshot AND a custom image (two artifacts, same data):**

- **Snapshot** (`s-7xv3yfag0rlyz5dgvu43`) — cheap (~¥35–50/month), keeps
  the source tree recoverable verbatim. Use this for long-term archival
  and to seed a new build disk.
- **Custom image** (`m-7xv7h5qzkbvbrw7qmcty`, status `Available`) — lets
  you skip the ~30–50 GB download / extract / disk-format step on a new
  instance launch. `RunInstances --ImageId m-7xv7h5qzkbvbrw7qmcty` gives
  you a working build VM in 1–2 min instead of 30–60 min. Image storage
  on top of the snapshot is essentially free until you actually use it.

**Restore / reuse recipes (verified 2026-09-14):**

```bash
# A) Launch a new build VM directly from the custom image (fastest).
aliyun ecs RunInstances --region cn-guangzhou \
  --ImageId m-7xv7h5qzkbvbrw7qmcty \
  --InstanceType ecs.u1-c1m8.2xlarge \
  --InstanceChargeType PostPaid \
  --VSwitchId vsw-7xvvy64syomut0vdu6iin \
  --SecurityGroupId sg-7xv0xvsywi6cm82ea65c \
  --KeyPairName qalos-aosp-key-ed25519 \
  --SystemDisk.Category cloud_essd --SystemDisk.Size 500

# B) Create a new disk from the snapshot, attach to any instance.
aliyun ecs CreateDisk --region cn-guangzhou \
  --SnapshotId s-7xv3yfag0rlyz5dgvu43 \
  --Size 500 --Category cloud_essd
aliyun ecs AttachDisk --region cn-guangzhou \
  --InstanceId i-<your-instance> \
  --DiskId d-<new-disk>

# C) Extract the tarball once the disk is mounted (inside the VM).
cd /
tar -xzf /aosp-source-20260914.tar.gz
# Restores /aosp-extracted/aosp/ exactly as it was on 2026-09-14.
```

**Cost to keep both artifacts in cn-guangzhou idle:**

| Artifact | Standing cost | Notes |
|---|---|---|
| Snapshot `s-7xv3yfag0rlyz5dgvu43` (500 GB source, ~315 GB actual after dedup) | ~¥35–50/month | Pay-as-you-go. Cheapest long-term storage. |
| Custom image `m-7xv7h5qzkbvbrw7qmcty` | ~¥0 (while unused) | Image storage is free until first use, then billed by size. |
| Instance + 500 GB disk (if recreated from snapshot/image) | ~¥250–300/month when stopped; ~¥450–550/month running | Don't keep a parked instance — restore on demand. |

**Do NOT use this snapshot for the warm-image fast path.** The warm
image pattern (see §2.2) is a small image with prebuilts + AOSP source
ready to `repo sync` and build. This snapshot is a **clean-source**
artifact, not a warm image. If you want a warm image, build one from
this snapshot first (`RunInstances` from `m-7xv7h5qzkbvbrw7qmcty`,
run `tools/do-build.sh --phase preflight` to warm ccache, then
`StopInstance` + `CreateImage`).

### 5.5 GCP fallback (Windows)

```powershell
.\tools\gcp-install.ps1                    # one-time: verify gcloud + auth
.\tools\gcp-smoke-test.ps1                 # optional: validate create+SSH+delete (~1 min, ~$0.004)
.\tools\gcp-setup-base.ps1                 # one-time: warm snapshot (~10 min)
.\tools\gcp-build.ps1                     # on-demand build (LLM should set up the monitor cron after)
.\tools\gcp-build.ps1 -InstanceType c3d-standard-16  # 64 GB RAM if c3d-highcpu-16 OOMs
.\tools\gcp-build.ps1 -MaxRuntimeMinutes 360 -KeepOnFailure  # debug: leave instance up
.\tools\gcp-build.ps1 -NetworkTier PREMIUM          # default is STANDARD; PREMIUM = Google's tier-1 backbone
```text

> **⚠️ `gcp-build.ps1` SSH-shutdown bug (DO NOT USE for builds > 10 min)**
>
> The `gcp-build.ps1` script's SSH call into the instance has a known shutdown-detection bug: when the remote `do-build.sh` process tree exits, the parent SSH session does not always close promptly. The script then sits "waiting" for **up to 4 hours**, until the SSH connection eventually drops for some other reason. At that point the script's `try/finally` block runs and **unconditionally stops and deletes the instance** — even if the build itself is healthy and was running via a separate `systemd-run` unit on the same instance.
>
> **Concrete 2026-09-04 incident:** `qalos-build-20260904-180634` was at 45% (`BUILD_RUNNING`, compiling libLLVM AArch64) for 4 hours, then the gcp-build.ps1 background task finally exited and deleted the instance. All 4 hours of compile progress were lost.
>
> **The correct pattern** for any AOSP build on GCP (1-6 hours):
>
> 1. `gcp-build.ps1` may create the instance and upload files, but should NOT own the cleanup.
> 2. The build itself must be launched via `systemd-run --unit=qalos-resumeN` (or equivalent detached unit) on the instance, so it survives gcp-build.ps1's eventual exit.
> 3. The **LLM monitor cron is the single owner of `gcloud compute instances delete`** — not the script (see "Build monitor (cron) — LLM-driven, not script-driven" below). The cron's step 6 is: "After downloads: `gcloud compute instances delete qalos-build-NAME --zone=Z --quiet` if present."
> 4. The proper long-term fix is patching `gcp-build.ps1` to remove the unconditional `try/finally` delete, or to add a `-NoAutoDelete` switch that the LLM can use when it wants the cron to own cleanup.
>
> **TL;DR:** for any build longer than ~10 min, treat `gcp-build.ps1` as a "create + upload" tool only, not a "wait for build" tool. Launch the actual build via `systemd-run` on the instance, and have the LLM monitor cron own the instance teardown.

**Cheapest viable machine:** `c3d-highcpu-16` Spot (16 vCPU, 32 GB, ~$0.13/hr) in `us-central1`. If the Java compile OOMs, upgrade to `c3d-standard-16` Spot (16 vCPU, 64 GB, ~$0.15/hr). Spot can be reclaimed with 30-second notice — `repo sync` is resumable and `ccache` survives a reclaim, so a mid-build preemption adds one retry round at worst.

**Network tier:** `-NetworkTier STANDARD` (default) routes egress through the public internet at ~$0.02/GB. `-NetworkTier PREMIUM` uses Google's tier-1 backbone at ~$0.08/GB but is faster and more reliable. For AOSP builds, the bulk of network traffic is `repo sync` from `android.googlesource.com` which is **inside Google's network and free regardless of tier** — so the tier mostly affects the final `scp` of artifacts back to the orchestrator (1-5 GB). Default to STANDARD; switch to PREMIUM if you see flaky network or you need the lower latency to Google's services.

**SSH transport:** the GCP scripts use `C:\Windows\System32\OpenSSH\ssh.exe` directly (not `gcloud compute ssh`). See §7.6. The script reads the public key from `%USERPROFILE%\.ssh\google_compute_engine` (generated on first `gcloud compute ssh` invocation) and uses the local Windows username (`$env:USERNAME`); the GCP guest agent auto-creates that user on the instance and drops the public key into its `~/.ssh/authorized_keys`.

**Build monitor (cron) — LLM-driven, not script-driven:** AOSP builds take 1-6 hours; an LLM session rarely sits with the user the whole time. The convention is: the **LLM** (mavis) sets up the monitor cron, NOT the script. A bare `.ps1` invocation (CI, scheduled task, another agent without `mavis` tools) shouldn't create crons it can't manage. After `gcp-build.ps1` reports `instance created: qalos-build-...`, the driving LLM should call:

```text
mavis cron create \
    --cron_name "qalos-build-<instanceName>" \
    --schedule "*/10 * * * *" \
    --prompt "<the prompt template from the end of this section>" \
    --session '{"mode":"sessionId","sessionId":"<this-session-id>"}'
```text
The cron ticks every 10 min, SSHes in for a one-liner status, and when the build finishes downloads the build log, all 5 image files, and the serial console output to `.pi/out/gcp-build/<instanceName>/`. It also `mavis cron delete`s itself once done or after 6 hours.

This convention applies to all three cloud paths: gcp / aliyun / DO. The script stays focused on what it does well (create / run / cleanup); the LLM stays focused on what it does well (cross-session state, cron lifecycle, smart decisions).

**Logging via gcloud CLI** — when investigating a failed build:

| What | Command | When useful |
|---|---|---|
| Serial console (boot, kernel, watchdog) | `gcloud compute instances get-serial-port-output <name> --zone=us-central1-a --port=1 --start=-1048576` | Boot failures, kernel panics, watchdog shutdown, why an instance won't come up. The script captures this automatically on every build to `<ArtifactDownloadDir>\serial-console.log` (the last 1 MB of the serial buffer). |
| Build log | `<ArtifactDownloadDir>\build.log` (downloaded by the monitor cron) or `tail -f` via SSH | AOSP build errors, Java heap OOMs, missing tools |
| Repo sync log | `~/aosp/.qalos-logs/repo-sync.log` on the instance | Network errors during `repo sync` |
| Cloud Logging | `gcloud logging read 'resource.type=gce_instance AND resource.labels.instance_id=<id>' --limit=50` | syslog + agent logs forwarded to Cloud Logging. Requires the Ops Agent to be installed on the instance (not done by `setup-droplet.sh`; install with `gcloud compute instances ops-agents policy create ...` if you want this). |
| Spot preemption notice | `gcloud compute operations list --filter="operationType=compute.instances.preempted"` | Was the instance killed by Spot reclaim? |

## 5.5. Two-hop AOSP sync via Linux box (Aliyun workaround)

Aliyun ECS in cn-hangzhou **cannot reach** `android.googlesource.com`, `gerrit.googlesource.com`, `storage.googleapis.com`, or GitHub — it is behind China's firewall. The workaround: a Linux box on the open internet acts as the AOSP source gateway.

**One-time SSH key setup (from Windows):**

```powershell
# 1. Generate key pair (one-time)
ssh-keygen -t ed25519 -C "bramburn@windows" -f "$env:USERPROFILE\.ssh\id_ed25519_qalos"

# 2. Install public key on the Linux box (password auth needed once here)
Get-Content "$env:USERPROFILE\.ssh\id_ed25519_qalos.pub" | ssh bramburn@192.168.0.45 "mkdir -p ~/.ssh && chmod 700 ~/.ssh && cat >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys"

# 3. Verify passwordless login
ssh -i "$env:USERPROFILE\.ssh\id_ed25519_qalos" bramburn@192.168.0.45 "echo OK"
```

**Sync workflow (one command on the Linux box):**

```bash
# Run on the Linux box (192.168.0.45) as the user who has open internet:
mkdir -p ~/aosp && cd ~/aosp
repo init -u https://github.com/bramburn/qalos -b main
repo sync -c -j8 --no-tags --no-clone-bundle
# Then tar and scp to Aliyun ECS:
tar -czf /tmp/qalos-aosp.tar.gz . --exclude='.repo' --exclude='.git'
scp /tmp/qalos-aosp.tar.gz <aliyun-user>@<aliyun-ip>:/path/to/aosp.tar.gz
```

**Why this works:** Aliyun ECS can **receive** inbound connections from anywhere — it just can't initiate outbound to Google. The Linux box pushes the synced source to Aliyun over SSH.

### 5.6 Known build & boot failures — documented on the website (2026-09-13)

The AOSP 15 qalos build **succeeded on attempt 11** (~47 min,
2026-09-13, Aliyun cn-guangzhou; ECS deleted). The **Windows
emulator boot of the artifacts failed** (9 attempts) and is still
under diagnosis. The full record lives in the website docs —
**pointer only** (this repo defers to linked docs; do not duplicate
content here):

- [`website/docs/qa-lab-os/aosp-15-build-journal.md`](website/docs/qa-lab-os/aosp-15-build-journal.md) — the 11-attempt build history, fix-commit chain, artifact contract, and the corrected boot-failure narrative.

- [`website/docs/qa-lab-os/emulator-boot-diagnosis.md`](website/docs/qa-lab-os/emulator-boot-diagnosis.md) — boot-failure evidence trail, hypothesis verdicts (WHPX / cmdline / initrd ruled out), most-plausible cause (paravirt bare hardware → LAPIC-timer window; kernel-version secondary), ranked experiments, do-not-try list.

- [`website/docs/qa-lab-os/emulator-loading-recipe.md`](website/docs/qa-lab-os/emulator-loading-recipe.md) — the minimal file set (kernel / ramdisk / system / userdata; no super/vbmeta/boot), verified qalos sysdir state, AVD config fixes, cold-boot command, verification steps.

Read the diagnosis + recipe pages **before** repeating any boot
experiment — the old "kernel hangs at zonelists" theory is
disproven (log truncation on force-kill faked it).

## 5.7. Local LAN Ubuntu access — see `docs/ssh-access.md`

Local Linux boxes on the LAN (`192.168.0.44`, `.45`, `.46`, `.132`)
are used as AOSP sync gateways and ad-hoc dev hosts. Connecting from
Windows has a recurring PATH gotcha (`ssh` is not in cmd.exe's PATH by
default) and a stale `~/.ssh/config` that points the wrong key at
`.45`.

**Full reference:** [`docs/ssh-access.md`](docs/ssh-access.md). Read
that file before connecting — it has the verified-key inventory, the
recommended config snippet, the PATH-fix one-liner, and a pitfall
list. No secrets are duplicated here.

Key facts (mirror for quick scan):

- User on every box: `bramburn`.

- Verified-working key on `.45`: `id_ed25519_qalos`. Legacy `.44` /
  `.132` entries still use `timetracker_deploy_new` — verify before
  relying on them.

- One-liner from PowerShell:
  `ssh -i "$env:USERPROFILE\.ssh\id_ed25519_qalos" bramburn@192.168.0.45`.

## 6. Cost rules

| Item | Standing | Per AOSP build |
|---|---|---|
| Local Linux box | $0 | $0 |
| DO `qalos-build-warm` snapshot | $0.40/mo | — |
| DO Spaces | $5/mo | (storage for build artifacts) |
| DO build droplet (`c-8`) | $0 | $0.50-0.80 |
| Aliyun `qalos-build-warm` custom image (8-12 GB ESSD PL1) | **~¥8-12/mo** (corrected 2026-09-09) | — |
| Aliyun `aosp-source-clean-20260914` snapshot (cn-guangzhou, snapshot `s-7xv3yfag0rlyz5dgvu43`, image `m-7xv7h5qzkbvbrw7qmcty`, 500 GB source / ~315 GB actual after dedup) | **~¥35-50/mo** (added 2026-09-14, see §5.4.9) | — |
| Aliyun build ECS (`g7a.16xlarge` spot, 1.5 h) | $0 | ~¥9 (compute + disk + egress) |
| Aliyun egress (scp 3 GB to UK) | $0 | ~¥0.4 (only 3 GB; not 10) |
| GCP `qalos-build-warm` snapshot (incremental, ~1 GB actual data on 200 GB disk) | ~$0.03/mo | — |
| GCP build (`c3d-highcpu-16` Spot, 6h, us-central1) | $0 | ~$0.76 |
| GCP build (`c3d-standard-16` Spot, 6h, us-central1) | $0 | ~$0.92 |

**Idle project cost if you only use the local box: $0.**
**Idle project cost if you maintain the DO fallback: ~$5.40/month.**
**Idle project cost if you maintain the Aliyun fallback: ~¥45-65/month** (warm image ¥8-12 + clean-source snapshot ¥35-50, both kept as of 2026-09-14; warm image at ESSD PL1 ¥1/GB/month on 8-12 GB is ¥8-12, not ¥1).
**Idle project cost if you maintain the GCP fallback: ~$0.03/month (warm snapshot is incremental — only ~1 GB of actual data, not the full 200 GB disk).**

See [`tools/aliyun/build-cost.md`](tools/aliyun/build-cost.md) for
the full Aliyun cost breakdown and the cost-scaling tips.

## 7. Aliyun-specific gotchas

These cost time on the first Aliyun integration. Documented so the next person doesn't re-discover them. The full list is in the [docs site](https://bramburn.github.io/qalos/docs/reference/gotchas/); the most important:

### 7.1 `DescribeInstanceTypes` ≠ in-stock

`DescribeInstanceTypes` returns the catalog; use `DescribeAvailableResource --DestinationResource InstanceType` to check zone stock. T5 burstable instances are particularly zone-limited.

### 7.2 `--InstanceType` on `DescribeAvailableResource` is unreliable as a filter

Drop the filter, get the full in-stock list, then filter in `jq` (shell) or PowerShell. The scripts already do this.

### 7.3 `DeleteInstance` on a `Running` instance can return `SDK.ServerError`

Always `StopInstance` first, wait for `Stopped`, then `DeleteInstance`. The scripts do this in the `trap`/`finally` block.

### 7.4 New accounts have a `RunInstances` rate limit

1-2 `RunInstances` per minute on day one. If you see `SDK.ServerError` after a few rapid retries, wait 60-90s. The `aliyon()` helper already retries 4 times with backoff.

### 7.5 The `aliyun` CLI suppresses error details

`ERROR: SDK.ServerError` and nothing else. Parse stdout (which is JSON), never trust the bare stderr. The `aliyon()` helper handles this.

### 7.6 GCP `gcloud compute ssh` uses PuTTY/Plink on Windows and fails against modern Linux

**The hardcoded Plink path:** `C:\Program Files (x86)\Google\Cloud SDK\google-cloud-sdk\lib\googlecloudsdk\command_lib\util\ssh\ssh.py:206-210`. As of SDK 583.0.0 (core 2026.08.31) it's still PuTTY-on-Windows, hardcoded. Two symptoms:

1. **IAP tunneling fails**: `gcloud compute ssh --tunnel-through-iap ...` → Plink's TLS handshake to `tunnel.googleapis.com:443` is rejected with "Remote side unexpectedly closed network connection". Affects Windows hosts behind corporate firewalls, TLS-inspection proxies, or where Plink's TLS version mismatch doesn't match the IAP proxy.

2. **Direct SSH fails against Debian 12 / OpenSSH 8.8+**: "Server refused public-key signature despite accepting key! (server sent: publickey)". Plink 0.83's SHA-1 RSA signature isn't in the server's `PubkeyAcceptedAlgorithms`. Affects every modern Linux distro: Debian 12, Ubuntu 22.04+, RHEL 9, etc.

**Why the build scripts don't use `gcloud compute ssh`:** both errors above manifest in any gcloud-based SSH call. The orchestrator scripts (`gcp-smoke-test.ps1`, `gcp-setup-base.ps1`, `gcp-build.ps1`) instead call Windows OpenSSH directly:

```powershell
& 'C:\Windows\System32\OpenSSH\ssh.exe' -i "$env:USERPROFILE\.ssh\google_compute_engine" `
    -o StrictHostKeyChecking=no -o UserKnownHostsFile=NUL `
    "$env:USERNAME@<external-ip>" '<command>'
```text
OpenSSH 9.5p2 (preinstalled on Windows 10 1809+ and Server 2019+) handles modern algorithms out of the box. Same for `scp.exe`.

**The proper long-term fix** is patching `ssh.py:206` to flip the `if platforms.OperatingSystem.IsWindows():` condition so OpenSSH is used even on Windows. The file lives in `C:\Program Files (x86)\` which is a protected path — needs PowerShell as admin to edit. The patch:

```diff

-    if platforms.OperatingSystem.IsWindows():
+    if platforms.OperatingSystem.IsWindows() and not os.environ.get('QALOS_GCP_USE_OPENSSH'):
       suite = Suite.PUTTY
       bin_path = _SdkHelperBin()
     else:
       suite = Suite.OPENSSH
       bin_path = None
```text
If the patch is ever applied, all three `gcp-*.ps1` scripts can switch back to `gcloud compute ssh`/`gcloud compute scp` and drop the native OpenSSH helpers.

### 7.7 Aliyun ECS cannot reach `android.googlesource.com` — use two-hop sync

Aliyun ECS in cn-hangzhou (and likely all cn-* regions) **cannot reach** Google's AOSP infrastructure. Verified 2026-09-10 from an `ecs.g7a.*` Spot instance:

| Destination | Result |
|---|---|
| `gerrit.googlesource.com` | Connect timeout |
| `android.googlesource.com` | Connect timeout |
| `storage.googleapis.com` | 403 Forbidden |
| `github.com` | TLS errors |
| `mirrors.aliyun.com/android.googlesource.com` | HTML page only — **not a real git mirror** (`git ls-remote` returns 404). Per Aliyun's own mirror portal, AOSP is not a first-class supported mirror. |

**The correct pattern:** use a Linux box with open internet (192.168.0.45) as the AOSP sync gateway. See §5.5 for the full SSH setup and two-hop sync workflow.

Do not attempt `repo init`/`repo sync` directly on the Aliyun ECS — it will hang or fail on every AOSP project. Do not try `mirrors.aliyun.com` as a substitute — it is not a real git mirror.

### 7.8 Aliyun OSS internal endpoint is 5–10× faster than public (2026-09-11)

**Rule:** when downloading large data into an Aliyun ECS, **always** use the
`-internal` endpoint (`oss-cn-<region>-internal.aliyuncs.com`) instead of the
public one. The internal endpoint is on Aliyun's private backbone, so:

- **No internet egress charge** for the download.

- **5–10× higher throughput** because it doesn't traverse the public internet.

- **No DPI throttling** — port 443 between Aliyun ECS and OSS internal is unmetered.

Measured 2026-09-11 on cn-hongkong, downloading 35.5 GB across 339 files
from the same OSS bucket:

| Endpoint | Throughput | Wall time |
| --- | --- | --- |
| `oss-cn-hongkong.aliyuncs.com` (public) | ~16 MB/s | ~37 min |
| `oss-cn-hongkong-internal.aliyuncs.com` (internal) | ~110 MB/s | ~5 min |

**Why this matters:** if you're scripting a download, you'll use the public
endpoint everywhere by default. The `-internal` variants exist per region
(oss-cn-hangzhou-internal, oss-cn-shanghai-internal, oss-cn-hongkong-internal,
oss-cn-guangzhou-internal, etc.) and they only work from inside an Aliyun
ECS in the same region. Don't try to use them from outside Aliyun — they're
not publicly resolvable.

**Apply when:** any large-data transfer into an Aliyun ECS (artifacts,
source trees, model checkpoints). For uploads from outside Aliyun, you
have to use the public endpoint (the only one resolvable from the
internet), so the upload speed is limited to whatever your ISP+Aliyun
public routing allows.

### 7.9 ECS sizing for 100+ GB archive extraction (2026-09-11)

**Rule:** for extracting a zstd-compressed tarball of ~35 GB into a
~127 GB directory tree, **don't use ecs.u1-c1m2.large (2 vCPU / 2 GB RAM)**.
The 2 GB RAM is too small — the OS will swap aggressively during
the 127 GB write phase, and the I/O saturation will make SSH
effectively unresponsive (every `du` or `ls -la` times out).

**What to use instead:**

- **For just downloading the source** (no extraction): ecs.u1-c1m2.large
  is fine — the bottleneck is network, not CPU/RAM.

- **For extracting and snapshotting the source**: at least
  ecs.u1-c1m4.large (4 vCPU / 8 GB RAM) — or 4 vCPU / 16 GB to be safe.
  The cat + zstd + tar phases are all single-process and memory-hungry,
  and 2 GB triggers constant swap.

- **For the actual build** (running `m -jN`): at least 64 GB RAM
  (see `tools/aliyun/build-cost.md`). 2 vCPU / 2 GB will not start
  soong bootstrap without OOMing.

**Why the cheap 2 vCPU / 2 GB feels appealing but isn't for this
phase:** at ¥0.15/hour, the difference between 2 vCPU and 4 vCPU is
¥0.10/hour. If the extraction takes 2 hours either way (because
the bottleneck is single-thread zstd), the saving is ¥0.20. The cost
of being stuck on a non-responsive ECS for an extra hour of human
debugging is way more than that.

### 7.10 Three-phase extraction: cat | zstd | tar, not one pipe (2026-09-11)

**Rule:** when extracting a multi-volume zstd-compressed tarball
like `aosp.zst.000` … `aosp.zst.338`, **always** split into three
explicit phases with on-disk intermediates. Don't use a single pipe
like `cat aosp.zst.* | zstd -d | tar -xf -`.

**Why:**

1. **Command-line length**: `cat aosp.zst.000 aosp.zst.001 ... aosp.zst.338`
   on the command line is 339 × ~12 chars = ~4 KB. Most shells handle
   this fine, but `tar -cf -` invoked via subprocess from another shell
   sometimes truncates at the first SIGPIPE. Explicit `cat aosp.zst.* > aosp.tar`
   is unambiguous.

2. **Debuggability**: each phase has a measurable output file. If
   phase 2 fails at 80%, you can resume from phase 2 without
   re-doing phase 1. If you have a single pipe, you restart from zero.

3. **Resource isolation**: phase 1 (cat) is I/O-bound, phase 2 (zstd)
   is CPU-bound (single-threaded, no `-T0`), phase 3 (tar) is I/O+metadata
   bound. A single pipe mixes all three so you can't tell which one is slow.

4. **Failure visibility**: if zstd errors with "invalid frame", you'll
   see it in phase 2's output. In a single pipe, the error appears
   at the tail of a 127 GB tar failure and is much harder to diagnose.

**Concrete recipe (proven 2026-09-11):**

```bash
# Phase 1: concatenate. Reads 339 × 100 MB, writes 1 × 35 GB.
# Wall time on 2 vCPU + ESSD PL1: ~12 min.
echo "=== Phase 1: concatenate ===" && date
cat /aosp/aosp.zst.000 /aosp/aosp.zst.001 ... /aosp/aosp.zst.338 > /aosp/aosp.tar
echo "=== Phase 1 done ===" && date && ls -la /aosp/aosp.tar

# Phase 2: decompress. Reads 35 GB compressed, writes 127 GB raw.
# Single-threaded zstd (zstd -T0 would help but adds RAM pressure on
# 2 GB ECS — measure first). Wall time on 2 vCPU: 30-60 min.
echo "=== Phase 2: zstd decompress ===" && date
zstd -d /aosp/aosp.tar -o /aosp/aosp.tar.raw
echo "=== Phase 2 done ===" && date && ls -la /aosp/aosp.tar.raw

# Phase 3: extract. Reads 127 GB raw, writes ~127 GB of files.
# Wall time on 2 vCPU: 5-10 min.
echo "=== Phase 3: tar extract ===" && date
mkdir -p /aosp-extracted
tar -xf /aosp/aosp.tar.raw -C /aosp-extracted/
echo "=== Phase 3 done ===" && date && du -sh /aosp-extracted/

# Clean up intermediates (saves 162 GB before snapshot).
rm /aosp/aosp.tar /aosp/aosp.tar.raw /aosp/aosp.zst.*
```

**Disk budget for the extraction:** 35 GB compressed + 35 GB
intermediate tar + 127 GB decompressed + 127 GB extracted = 324 GB
peak. A 300 GB disk will run out. Plan for ≥500 GB, or delete the
compressed volumes after phase 1.

### 7.11 Orchestrator-host → sync-host SSH: macmini2024 is always on (2026-09-25)

> **The LLM-driven orchestrator (this Windows host, `icelabz.net`)
> has a permanent SSH path to `macmini2024` (the UK source /
> `ossutil` host) and can run commands there at any time.** Use this
> path for anything that needs the Aliyun CLI or AOSP source staging
> without leaving the orchestrator. **No cron, no scheduled task, no
> SSH tunnel needed** — macmini2024 is on the user's home LAN
> (192.168.0.46, Ubuntu 24.04, always on).

**Connection details (verified 2026-09-25):**

| Item | Value |
| --- | --- |
| Host | `macmini2024` = `192.168.0.46` (Ubuntu 24.04, NOT macOS — name is misleading) |
| User | `bramburn` |
| SSH key (Windows host) | `C:\Users\bramburn\.ssh\id_ed25519_qalos` |
| SSH key (macmini side) | already in `~/.ssh/authorized_keys` for `bramburn` |
| `~/.ssh/config` entry on Windows? | **No** — entries exist for `.44`, `.45`, `.132` only. Always pass `-i` inline. |
| Password? | None (`BatchMode=yes` works) |

**The single-line recipe:**

```powershell
ssh -i "$env:USERPROFILE\.ssh\id_ed25519_qalos" `
    -o StrictHostKeyChecking=accept-new `
    -o ConnectTimeout=5 `
    -o BatchMode=yes `
    bramburn@192.168.0.46 "cmd"
```

**What lives on macmini2024 that the orchestrator needs:**

- `ossutil` + `aliyun` CLIs at `/usr/local/bin/`.

- AK config at `~/.aliyun/config.json` — `LTAI5tC9qUFDa6FWKT5hzBH8`
  (the **BH8** identity from §5.4.1). The Windows-side `aliyun configure list`
  shows a different AK (`...ZGd`); don't use that for qalos.

- `~/.bashrc` and `~/.profile` persist `ALIYUN_RAM_USER` and
  `ALIYUN_ACCOUNT_ID` so any non-interactive shell is auth-ready.

- AOSP source tree at `~/aosp/` (after `repo sync`).

- Staging dir `~/aosp_volumes/` (the 339 × 100 MB zstd-split tarballs).

- Any prior build outputs at `~/aosp/out/`.

**Use cases:**

1. **Run the §5.4.7 verification test** (5 MB `ossutil cp` against
   `oss-accelerate.aliyuncs.com` vs the public endpoints) — see
   §5.4.7 "Verification test before committing".

2. **Probe Aliyun bucket / ECS state** without launching an SSH
   session from this Windows box (which would need its own aliyun CLI

   - AK + region config).

3. **Stage the AOSP source tree** (compress + split) before shipping
   to Aliyun. The §5.4.5 / §5.4.7 recipes assume `~/aosp_volumes/`
   already exists on macmini2024.

4. **Pull build artifacts** from the build VM via the
   `qalos-serve-artifacts.py` token-gated HTTP server, after the LLM
   monitor cron reports the artifact URL.

**Important constraints (do NOT confuse):**

- **Port-22 DPI throttling (§5.4.4) is between macmini2024 and
  cn-guangzhou ECS**, NOT between this Windows host and macmini2024.
  SSH from `icelabz.net` → `192.168.0.46` is unmetered LAN
  throughput (~50 MB/s sustained).

- **macmini2024 can't run soong bootstrap in reasonable time**
  (existing agent memory entry, 2026-09-11) — it is a **staging**
  host, not a build host. The build runs on the cn-guangzhou ECS.

- **Don't run long-running build commands over this SSH.** The
  §5.4.2 / §5.4.5 / §5.4.7 flows always launch the build on the
  cloud VM (cn-guangzhou ECS), not on macmini2024.

**Failure modes:**

| Symptom | Fix |
| --- | --- |
| `Permission denied (publickey)` | Wrong key. Confirm `Test-Path "$env:USERPROFILE\.ssh\id_ed25519_qalos"` is True; the default `id_ed25519` does not exist here. |
| `Connection timed out` | macmini2024 may be rebooting or off the LAN. `Test-Connection 192.168.0.46 -Count 1 -Quiet` first; if False, the user needs to wake it. |
| `Host key verification failed` | Add `-o StrictHostKeyChecking=accept-new` (already in the recipe). |
| SSH hangs after key exchange | Unusual on the LAN path. If it happens, fall back to the user's existing tunnels. |

**Disk budget for the extraction:** 35 GB compressed + 35 GB
intermediate tar + 127 GB decompressed + 127 GB extracted = 324 GB
peak. A 300 GB disk will run out. Plan for ≥500 GB, or delete the
compressed volumes after phase 1.

## 8. Known limitations / open work

- **Aliyun build scripts removed 2026-09-09.** `tools/aliyun-build.ps1`
  and `scripts/aliyun-build.sh` were deleted via `mavis-trash`
  on 2026-09-09. They had three known bugs (B-1: undefined
  `$ddidx` typo in the wait loop; B-2: `--SecurityGroupId $sgId
  --VSwitchId $vswId` use variables that are never loaded from
  the state file; B-3: the script blocks on `ssh "bash
  /tmp/do-build.sh"` for 1-6 hours, the same shape that bit the
  GCP path on 2026-09-04). The LLM-driven path is the only
  workflow; see [`tools/aliyun/AGENTS.md`](tools/aliyun/AGENTS.md).
  The smoke test and setup-base scripts (which don't have the
  SSH-blocking bug) remain on disk.

- **`do-build.sh` uploads to DO Spaces.** This is wrong for the Aliyun and GCP paths. Both pull artifacts via `scp` (Aliyun incurs ~¥0.4 egress per build for 3 GB; GCP pulls via native `scp.exe` at no egress cost within the region). The clean fix is a `BUILD_UPLOAD_BACKEND=scp|spaces|oss|gcs|none` env var. Now done for the GCP path — `do-build.sh` skips upload when `SPACES_BUCKET` is empty.

- **`default.xml`'s `aosp` remote — FIXED 2026-09-04.** The qalos default.xml used to include `upstream.xml` (a verbatim copy of AOSP's default.xml) which defined `<remote name="aosp" fetch=".."/>`. Under AOSP that resolves to `https://android.googlesource.com/`, but under qalos (`https://github.com/bramburn/qalos.git`) it resolves to `https://github.com/bramburn/`. `repo sync` on a fresh clone of qalos therefore tried to fetch every AOSP project from this fork and failed with "Unable to fully sync the tree / Downloading network changes failed". The fix: removed the duplicate `<remote name="aosp">` from `upstream.xml` and added the canonical definition to `default.xml` with an absolute `fetch="https://android.googlesource.com/"` URL. The `repo` include parser accepts this (the comment that said it rejected duplicates was referring to redefining a remote with different attributes in the same file; the include gets a fresh namespace, so a single canonical definition in the parent manifest is fine).

- **No GH Actions path for Aliyun or GCP.** `.github/workflows/build.yml` is DO-only. Adding parallel `build-aliyun.yml` and `build-gcp.yml` workflows is straightforward but requires GitHub secrets to be set first.

- **GCP SSH workaround is local to the orchestrator scripts.** The right long-term fix is patching `gcloud/.../ssh.py` (see §7.6) so the gcloud CLI uses OpenSSH on Windows. The patch needs admin and is a one-line change. Until then, the `gcp-*.ps1` scripts carry their own `Invoke-Ssh` / `Invoke-ScpUpload` / `Invoke-ScpDownload` helpers using Windows OpenSSH. The same primitives are documented for use outside the orchestrator in [`tools/gcp/AGENTS.md`](tools/gcp/AGENTS.md) §2 (Transport) — including the PowerShell `$(...)` and quote-stripping traps that make inline remote commands unreliable.

- **`docs/` legacy folder is not yet removed.** Old links may still point to `docs/local-build.md`, `docs/setup.md`, `docs/agent-brief.md`. They redirect to the new docs site (see `docs/README.md`). Will be removed in a follow-up commit.

- **Docusaurus site preview requires Node 18+ locally.** The `deploy-docs.yml` workflow handles this on the GH Actions runner. For local preview (`cd website && npm install && npm run start`), you need Node 18+ on your own machine.

## 8.1. QA Lab OS v0 followup work

The v0 of the QA Lab OS shipped on `feat/qa-lab-os-v0` (4 commits:
`4ddd890`, `59ad3e6`, `22f3cd1`, `bccbfb8`). The followup work for
v1 / Phase 2 is recorded in detail at
[`website/docs/qa-lab-os/followup-work.md`](website/docs/qa-lab-os/followup-work.md)
(human-facing mirror). The short version:

- **Bugs caught by the AOSP-15 download-and-dry-run** (all fixed in
  `fix-ups-2`, but the same review pattern caught them — see
  `website/docs/qa-lab-os/lessons-learned.md`):

  - M-A — `len(sys.argv > 1)` typo in patch 0004 → `len(sys.argv) > 1`.

  - M-B — URL-decode missing in mock `_parse_query` → added
    `urllib.parse.unquote_plus`.

  - M-C — `mActivityManager` field was dead → now used by `forceStop`
    for real `IActivityManager.forceStopPackage` (replaces the
    silently-broken `ActivityManager.killBackgroundProcesses`).

  - Patch 0001 was unnecessary because the `services.core-sources`
    filegroup's `srcs: ["java/**/*.java"]` glob already covers our
    copied `com/qalos/remotectl/*.java` → deleted.

  - Patch 0004's anchor was wrong for AOSP 15 (referenced the
    removed `traceBeginAndSlog` static method and bare `traceEnd()`)
    → rewritten to match the actual AOSP 15 pattern
    (`t.traceBegin` / `t.traceEnd` on a local `Trace t` instance).

- **Should-fix items from the v0 second-pass review**, deferred
  until v1:

  - S-A — `ActivityManager.getLaunchIntentForPackage` is deprecated
    in API 33+; migrate to `PackageManager.getLaunchIntentForPackage`.

  - S-B — `Display.getRealSize(Point)` is deprecated in API 30+;
    migrate to `WindowManager.getCurrentWindowMetrics().getBounds()`.

  - S-D — `getDisplayWidth` + `getDisplayHeight` make two Binder
    round-trips; combine into one `getDisplaySize` AIDL call.

  - S-E — `Bitmap.compress` runs on the binder thread for 100-200 ms;
    move to a worker `ExecutorService`.

  - S-F — `MotionEvent.recycle()` is also deprecated in API 28+;
    drop the call.

  - S-H — `apply-qalos.sh` silently ignores unknown flags; add a
    default arm to the case statement.

  - S-I — patch 0004's regex still requires a literal
    `InputManagerService` class name; broaden the anchor so a
    future rename does not break the patch.

- **Deferred review items** (F-1.16, F-2.3, F-2.4, F-3.3, F-3.6):
  `display_size` cache invalidation on rotation, per-client rate
  limit on `/screenshot`, structured error codes, dispatch table
  for `HttpApiServer`, `QaLabError.code` / `http_status` fields.

- **Nit items**: mixed `m`-prefix vs `_`-prefix conventions, lost
  `/* paramName */` style markers, `command -v python` fallback
  for AOSP build images that only ship `python`, etc.

- **v1 features** (per the original PRD Phase 1.5+, scoped by
  `decisions.md#d-005a`):

  - `long_press`, `swipe`, `pinch` gesture endpoints.

  - LLM agent loop template (Python skeleton) that consumes the
    agent-developer-guide pattern.

  - Multi-device orchestration helpers (the Python client is
    thread-safe; just need a barrier-sync helper).

- **Phase 2** (explicitly deferred per D-006, D-007, and the PRD's
  "What's NOT in v0" list):

  - KernelSU-Next + SuSFS kernel hiding on physical Pixel 7.

  - GPS spoofing (Smali patch on `services.jar` or custom
    `LocationProvider` HAL).

  - Play Integrity bypass (TrickyStore + keybox injection; the
    ethical-grey-zone path).

  - iOS support (XCUITest + WebDriverAgent on a Mac).

  - Sensor injection (accel / gyro / barometer) for a navigation
    test rig.

The next branch (`feat/qa-lab-os-v1`) should pull the should-fix
items and the gesture endpoints into one cohesive change. Do NOT
mix the v0 followup with new features; the diff is already non-trivial
on this side.

## 8.2. AOSP dry-run verification workflow

**Any patch that modifies an upstream AOSP file MUST be validated
against the actual upstream source before the patch is considered
ready.** Self-review of the patch as text misses real mismatches
because the author sees what they expect to see.

The full recipe is in
[`website/docs/qa-lab-os/dry-run-workflow.md`](website/docs/qa-lab-os/dry-run-workflow.md)
(human-facing, copy-pasteable PowerShell + bash). The short
version:

1. **Fetch** the real upstream file from
   `https://android.googlesource.com/platform/frameworks/base/+/refs/tags/<AOSP-tag>/<path>?format=TEXT`
   (base64, no newlines).

2. **Decode** with `[Convert]::FromBase64String` (PowerShell) or
   `base64 -d` (bash).

3. **Drop** it into a fake AOSP working tree at the right relative
   path.

4. **Run** the patch script against the tree. If `check-patches.py`
   exits non-zero, the anchor is wrong; fix it.

5. **Diff** the result against the pristine copy. The diff IS
   the patch; if it surprises you, the patch is wrong.

The v0 had three real bugs that two 4-pass reviews missed; the
dry-run caught all three. The full history is in
[`website/docs/qa-lab-os/lessons-learned.md`](website/docs/qa-lab-os/lessons-learned.md).

**Skip this workflow only if the patch is editing a qalos-owned
file** (under `device/qalos/`, `packages/apps/QaLab/`,
`vendor/qalos/`, etc.). The workflow is for patches that modify
files in upstream AOSP repos.

### 8.2.1. Known gap: dry-run validates mechanics, not build behaviour

The dry-run workflow above proves that the **patch applies cleanly**
to the upstream file, but it does **not** prove that the patched
file will **build** under AOSP 15's metalava API-lint checks. This
gap caused a 2h 28m cloud build of v0.1.1 to fail at the 96% mark
on the UnflaggedApi lint for a new `REMOTE_CONTROL` permission
added by patch 0002.

**Root cause:** `tools:ignore="UnflaggedApi"` in the source XML is
stripped by aapt2; metalava lints the **generated** `Manifest.java`,
where the `tools:ignore` never reaches. The proper AOSP 15
suppression is an entry in
`frameworks/base/api/lint-baseline.txt`. Patch 0002 now does both.

**Mandatory pre-flight before launching a cloud build:** every
`do-build.sh` (and its twin scripts) runs a targeted pre-flight
build of just the api-stubs target before the full `m -jN`. This
catches the metalava lint in 5-15 minutes, not 2-4 hours:

```bash

# Inside do-build.sh, immediately after `lunch` and before `m -jN`:
m -jN frameworks/base/api:api-stubs-docs-non-updatable \
    2>&1 | tee "$LOG_DIR/preflight.log" || {
        log "FATAL: preflight metalava check failed"
        log "  See AGENTS.md §8.2.1 for the fix:"
        log "  - frameworks/base/api/lint-baseline.txt for the new symbol, OR"
        log "  - Define an aconfig flag and reference it in the new code."
        shutdown_droplet
    }
```text
**Rule for future patches that touch the framework manifest,
APIs, or services:** after the dry-run succeeds (steps 1-5 above),
the pre-flight MUST be exercised end-to-end at least once on a
throwaway instance. Only after the pre-flight is green is it safe
to launch the full cloud build. This is the only reliable way to
catch the class of bug that costs hours of compute and dollars.

The local-host side of this rule is a "what to check before
launching" checklist (in this file), not a local build invocation
— we cannot install WSL on this machine, and there is no AOSP
toolchain on Windows. The actual pre-flight must run on a real
Linux instance.

## 9. Tactical next steps (for whoever picks this up)

1. **GCP is the cheapest and fastest new-account path right now.** The Aliyun account is blocked at 4 vCPU / 8 GB by risk-control gates.

   ```powershell
   .\tools\gcp-install.ps1                    # verify gcloud is working
   .\tools\gcp-setup-base.ps1                 # one-time: warm snapshot (~10 min)
   .\tools\gcp-build.ps1                      # kick the build
   ```

2. **Aliyun path is LLM-driven, not script-driven** (as of 2026-09-09).
   File a quota increase at
   `https://ecs.console.aliyun.com → 配额管理 → 提交配额申请`
   for the `ecs.g7a` family, 64 vCPU. Approval is typically
   < 1 business day. Then read
   [`tools/aliyun/AGENTS.md`](tools/aliyun/AGENTS.md) and run the
   four phases. The LLM-driven flow does not require the PS1
   scripts.

3. **Enable GitHub Pages** for the Docusaurus site: go to repo **Settings > Pages**, select **GitHub Actions** as the source. The next push to `main` will deploy.

4. **Apply branch protection** with the `gh api` command in `BRANCH_PROTECTION.md`.

5. **Add GH Actions paths** for Aliyun and GCP by copying `.github/workflows/build.yml` and following the pattern.

6. **The artifact-download path is now HTTP, not `scp`.** `do-build.sh`
   writes `/tmp/qalos-artifacts-url.txt`; the systemd unit's
   `ExecStartPost=` starts [`tools/aliyun/qalos-serve-artifacts.py`](tools/aliyun/qalos-serve-artifacts.py);
   the cron and the user download via `curl` or a browser.
   No `BUILD_UPLOAD_BACKEND` refactor needed for the Aliyun
   path; the `SPACES_BUCKET` DO path still uses `s3cmd`.

7. **AOSP source migration to Aliyun uses the HK relay** (proven
   2026-09-11). Don't try to ship 35 GB from the UK to
   `cn-guangzhou` directly — SSH is DPI-throttled to ~1 KB/s
   (§5.4.4) and the public OSS endpoint is blocked at the
   account level (§5.4.2). The working pattern: Mac Mini →
   HK OSS (public endpoint, ~9 MiB/s) → HK ECS via HK OSS
   internal endpoint (~110 MiB/s) → extract 127 GB → snapshot
   → `CopyImage` to cn-guangzhou → launch the build VM from the
   copied image. Full recipe in §5.4.5. Total wall time: ~2.5–3.5
   hours, dominated by zstd decompression on the small HK ECS.

## 10. TL;DR

- **Build locally.** 16 GB+ RAM, 200+ GB disk, Ubuntu 22.04+.

- **Cuttlefish runs the build locally on the same box — no emulator, no cloud.**
 `lunch aosp_cf_x86_64_phone-bp1a-userdebug` then
 `out/host/linux-x86/bin/launch_cvd --daemon`, then
 `adb -s 127.0.0.1:6520 shell` / <https://localhost:8443>. Verified end-to-end
 2026-12-13 (2 h 15 m build, `VIRTUAL_DEVICE_BOOT_COMPLETED`). See §5.1.1 and
 <https://bramburn.github.io/qalos/docs/getting-started/cuttlefish-local/>.
 Two things break it silently: fetching AOSP from the **anonymous** endpoint
 (partial-clone checkouts land empty and the build reports bogus "undefined
 module" errors), and `/dev/vhost-vsock` left at `root:kvm 0660` (`crosvm`
 exits with `Permission denied`).

- **Cloud is parked — we build locally.** The DO / Aliyun / GCP scripts are
 kept working as fallbacks but are **not provisioned**; don't create cloud
 resources unless asked. For reference when we re-enable them: DO has the
 battle-tested scripts (`doctl-*.ps1`); Aliyun is the LLM-driven path (read
 [`tools/aliyun/AGENTS.md`](tools/aliyun/AGENTS.md)); GCP is the cheapest
 new-account path (`gcp-*.ps1`, ~$0.76 for a 6h Spot build).

- **The on-host build is `do-build.sh`.** All three cloud paths invoke it. Don't fork it.

- **The Aliyun path is LLM-driven** as of 2026-09-09. The agent calls `aliyun ecs ...` via Bash, sets up a `mavis cron` to own teardown, and the build runs as a detached `systemd-run` unit on the instance. See [`tools/aliyun/AGENTS.md`](tools/aliyun/AGENTS.md).

- **AOSP source ships to Aliyun via the HK relay (§5.4.5).** Mac Mini → HK OSS (public) → HK ECS via HK OSS internal endpoint → extract 127 GB → `CreateImage` → `CopyImage` → cn-guangzhou. Direct UK → cn-guangzhou is unusable (~1 KB/s SSH, public OSS endpoint blocked at account level).

- **There is a clean-AOSP snapshot parked in cn-guangzhou (§5.4.9).** Snapshot `s-7xv3yfag0rlyz5dgvu43` + custom image `m-7xv7h5qzkbvbrw7qmcty` capture the exact AOSP source tree (sans `out/`, sans `out.stale.*`, with `aosp-source-20260914.tar.gz` at the root) from build attempt 11. To start a new build, launch directly from the image — don't redo the source upload.
- **Four safety nets** prevent orphaned cloud resources. Every new build script MUST implement them.

- **The warm image is the unit of cost optimization.** Pay ~¥8-12/month for the Aliyun image, ~$0.40/month for the DO snapshot, save 30 min per build.

- **GCP: use Spot with a retry mindset.** 30-second preemption notice means a mid-build reclaim costs one extra `m` round — `repo sync` and `ccache` survive it.

- **Aliyun: use `SpotAsPriceGo`** the same way. The build instance is destroyed on any exit; `do-build.sh`'s `MAX_RUNTIME_MINUTES` watchdog is the hard upper bound.

- **Read the gotchas (§7) before you debug Aliyun.** The CLI's error messages are useless; the gotchas are where the real signal is. New in 2026-09-11: §7.8 (OSS internal endpoint speed), §7.9 (ECS sizing for extraction), §7.10 (three-phase extraction).

- **The legal framework in `legal/` is the project's liability shield.** KYC + audit logging are mandatory for any commercial distribution. Contributors accept the CLA by submitting a PR. See §2.9 for the non-negotiables. Every document in `legal/` is currently DRAFT and must be reviewed by a solicitor before reliance.

- **The docs site is at <https://bramburn.github.io/qalos/>** and is the human-facing mirror of this file. Update both when you change architecture.
