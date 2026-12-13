---
sidebar_position: 1
---

# Getting started

:::note Current status — local builds only (2026-12-13)
We build and run qalos on the local Linux box. The cloud paths are **parked**:
their scripts and docs stay maintained as fallbacks, but nothing is
provisioned and no cloud credentials are needed to work on this repo today.
:::

## The active path

### 1. Local Linux box

The only active build path. ~$0 marginal cost, no rate limits, no SSH
round-trip — and it is the path that has been verified end to end.

**Prereqs:** Ubuntu 22.04+ (24.04 works), 16 GB+ RAM (32 GB recommended),
200+ GB free disk.

→ [Local build walkthrough](local-build.md)
→ [Cuttlefish on a local box](cuttlefish-local.md) — build **and boot** it

The verified baseline (2026-12-13) was an AOSP 15 `android15-qpr2-release`
tree built with `m -j24` in **2 h 15 m** and booted under Cuttlefish:
`VIRTUAL_DEVICE_BOOT_COMPLETED`, `adb -s 127.0.0.1:6520 shell` working, WebRTC
UI on `https://localhost:8443`. See the Cuttlefish page for the exact host
setup and the four failure modes that waste a day if you don't know them.

## Parked fallbacks

Kept working so we can re-enable a clean-room CI path deliberately. Do not
provision these unless someone asks.

| Path | Standing cost | Per build | Why you'd re-enable it |
| --- | --- | --- | --- |
| [DigitalOcean droplet](do-build.md) | ~$5.40/month (Spaces + warm snapshot) | ~$0.50-0.80 | Clean-room build that proves nothing on your box is influencing the result; sharing a build with a colleague |
| [Aliyun ECS](aliyun-build.md) | ~¥1/month (warm custom image) | ~¥7-14 | China-region run, or when DO is unavailable |
| [GCP Compute Engine](gcp-build.md) | $0 idle | ~$0.76 | Cheapest and fastest new-account path, no risk-control gates |

## What's the same everywhere

The AOSP build steps. `tools/do-build.sh` is the single on-host build script —
identical for local, DO, Aliyun and GCP; only the way you launch the machine
and the way you connect differ. See [Architecture overview](../architecture/overview.md).
