# PUBLISH-CHECKLIST — macOS arm64 standalone bundle

Audience: any agent or maintainer building/publishing the macOS bundle.
This file restores the procedure cited by `covtl-pipeline/RELEASING.md`
(step 3) — it was referenced there but had never been committed; the
2026-12-11 round rebuilt the bundle from the previous rounds' chain and
this checklist was then written down from that established procedure.

## What the macOS bundle is

A prebuilt macOS arm64 (Apple Silicon) `.app` inside
`COVTL-Console-macOS.zip` — assembled OUTSIDE CI (no macOS runner is
configured): the bundle only packages macOS arm64 wheels + the Python
runtime, so it can be cross-assembled on Linux. Honest limits, stated in
every release body:

- unsigned / not notarized (right-click > Open on first run);
- native arm64 code is NEVER executed during the build (smoke-tested on
  the CI twins for Windows/Linux, cross-checked here on Linux);
- no Intel build.

## Step 1 — pins

The bundle installs the published chain from PyPI. Use the CURRENT
coherent chain (bump together, never mix):

| Package | As of 2026-12-11 |
|---|---|
| covtl-console | 3.1.15 |
| covtl-synth | 1.2.7 |
| covtl-sandhi | 0.1.2 |

Python 3.12 exactly (the `vocaltractlab-cython` wheels are cp312).

## Step 2 — assemble (build chain)

Chain used by every round (scripts live with the build handoff; the
repo carries only this checklist):

1. `build_bundle.sh` — fresh sandbox, `pip download`/install the pinned
   chain for `macosx_arm64` + the python-build-standalone aarch64
   runtime; no local code is modified.
2. `make_app.sh` — lay out `COVTL Console.app` (Contents/{MacOS,
   Resources,runtime}, Info.plist with
   `CFBundleShortVersionString = <console version>`, launcher that runs
   `-m covtl_console` and opens the URL after `/api/health`).
3. `write_readme.sh` — README-macOS.txt + LICENSE-GPLv3.txt +
   THIRD_PARTY_NOTICES.md next to the .app.
4. `test_bundle.py` — structural tests on the .app BEFORE zipping
   (layout, launcher, Mach-O arm64 audit of every native file, shims,
   inventory + pinned versions, engine data (lexicons, 5-speaker
   registry), pure-python imports (G2P + sandhi + FastAPI server),
   CLI --help; must be 100% PASS).
5. `package_release.sh` — zip to **`COVTL-Console-macOS.zip`** (this
   exact name: download URLs and the QR codes on covtl.org target it —
   NEVER rename) + SHA256SUMS-macOS.txt.
6. `test_zip.py` — full QA on the final zip: sha256 vs SHA256SUMS,
   single top-level folder, key members present (Info.plist, binary,
   ui/index.html, registry.json, dist-infos of the exact pinned
   versions and NOTHING else covtl-*), no TIMIT/LDC content, no audio
   outside the libs' own test fixtures, executable modes 0o755,
   Info.plist keys. Must be 100% PASS on the zip that ships.

Deliverable of this step for a handoff build: the zip + a build report
(size, sha256 (lowercase hex), measured chain versions, full test_zip.py
output, build environment). NOTHING is published by the build step.

## Step 3 — publish

1. Release `macos-standalone` on `FBerthommier/covtl-console`: delete
   the previous release (KEEP the tag), re-create on the same tag with
   `make_latest=false` (windows-standalone stays the repo's --latest),
   title « COVTL Console - standalone macOS arm64 (<console version>) »,
   body carrying the honest limits above + the zip sha256, and upload
   the asset under its exact name.
2. Dispatch `attest-releases.yml` (input `targets=macos`), wait for
   success, then verify by digest:
   `GET /repos/FBerthommier/covtl-console/attestations/sha256:<digest>`.
3. covtl.org (`FBerthommier/covtl.org`, `index.html`, branch main):
   replace ONLY the macOS sha256 line (it appears 3x: download card,
   sha-box `id="sha-macos"`, copy-button `data-copy` attribute). QR
   codes are content URLs — NEVER regenerate them for a version bump.
   One commit; Pages redeploys itself; then re-fetch the served page
   and check the new sha appears and the old one is gone.

## Traps (do not relearn)

- A wrong/stale trusted publisher or a stale pin is invisible in job
  logs (HTTP 401) — check the PyPI project's Settings → Publishing page
  first when a single PyPI project repeatedly fails to upload.
- `pip --find-links` is NOT recursive — flat directory for local wheel
  resolution.
- The macOS release historically carried extra asset files
  (LICENSE/README/SHA256SUMS); since 3.1.15 it ships the zip only (the
  license and notices live inside the bundle) — either is acceptable,
  be consistent and say so in the release notes.
- Guardrails: TIMIT-460 / LDC audio never in any artifact; nothing
  publishes without green tests on the exact commit.
