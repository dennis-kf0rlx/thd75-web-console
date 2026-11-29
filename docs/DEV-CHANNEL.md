# Dev channel and release candidates

Status: **proposal for review.** No code changes accompany this document; it
describes how a long-lived `dev` branch would work for a project whose real test
bench is the TH-D75 itself.

## Why a dev channel here

`main` is the certified line: everything on it was installed and exercised by a
person (owner or Ria) against real hardware, so every commit is "as built". That
is a different contract from "CI is green". A `dev` branch is therefore not a
second trunk — it is the **release-candidate channel** whose purpose is to make
new features and supported platforms testable *from the repository*:

- testers install a candidate build the same way users install a release;
- nothing reaches `main` until the hardware matrix passes;
- `main` remains the known-good build for rollback and comparison.

CI can only check syntax, imports, the CAT parser and the installer fixture. The
gate is a human with a radio, a Pi, and a Mac.

## Branch model

- `main` — default branch, protected, promotion-only. Tags `vX.Y.Z`.
- `dev` — candidate line, cut from `main` once per release train, protected.
  Feature branches merge here first; missing platforms/features are finished
  here.
- `feat/…`, `fix/…` — short-lived branches cut from `dev`, merged back by PR.
- Promotion — `dev → main` PR after the matrix passes, merged with a **merge
  commit** (not squash) so `main` keeps the candidate history it was tested
  from. Then tag `vX.Y.Z` on `main`, then merge `main` back into `dev`.

Keeping `dev` per release train, not eternal, is what stops it drifting into a
second, stale product.

## Tags and channels

- Candidate: `vX.Y.Z-rc.N` on `dev`, published as a **pre-release**.
- Stable: `vX.Y.Z` on `main`, normal release.
- The `latest` download alias stays stable-only (GitHub excludes pre-releases
  from `latest`), which is exactly the safe default.
- The installer already addresses a specific version:
  `install.sh --version 0.2.0-rc.1` fetches
  `…/download/v0.2.0-rc.1/thd75-tools-v0.2.0-rc.1.tar.gz` (`install.sh:199-203`).
- There is deliberately **no branch install**. A moving branch has no checksum;
  the installer's SHA-256 check (`install.sh:217-220`) is the invariant that
  makes an install trustworthy. Candidates ship as rc tags, not as `dev`.

## Build identity

Testers must be able to say which build failed.

- The installer writes `~/.thd75-web-console/.thd75-install` with `version`,
  `installed_at`, and `source` (`install.sh:243-246`).
- `d75mon` already exposes `d75mon/0.2.0` (`d75mon/backend/d75mon.py:35,475`).
- `settings-ui` shows only the radio firmware `TH-D75 · V1.03`
  (`settings-ui/index.html:23`) — no tools version.
- Proposal: have the release workflow (`.github/workflows/release.yml`) write a
  small `build-info.json` (tag, commit, channel) into the tarball, expose it from
  `/api/status`, and render it in the UI footer. Small change; makes every
  hardware report attributable.

## Hardware test matrix (the gate)

Filled per candidate; linked from the promotion PR.

| Build (tag @ commit) | Platform | Transport | Install | Services | 255 read | Verified write | Both UIs | MCP exit / one USB reset | Result | Tester | Date |
|---|---|---|---|---|---|---|---|---|---|---|---|
| vX.Y.Z-rc.N | x86_64 desktop | USB | | | | | | | | | |
| vX.Y.Z-rc.N | Pi 3B+ | USB | | | | | | | | | |
| vX.Y.Z-rc.N | macOS | USB | | | | | | | | | |
| vX.Y.Z-rc.N | any host | Bluetooth SPP | | | | | | | | | |

Minimum before promotion: every supported platform listed in README, at least
one Bluetooth SPP pass, and an install performed from the published rc assets on
a clean host (not from a working tree).

## Promotion checklist (`dev → main`)

1. All feature PRs are merged into `dev`; `make check` and `make test-installer`
   pass there.
2. Tag `vX.Y.Z-rc.N` on `dev`; the release workflow publishes the assets as a
   pre-release.
3. Install the rc from the release URL on fresh hosts and run the matrix.
4. Matrix complete; regressions written down; README support claims and release
   notes updated.
5. Open `dev → main`, reference the matrix and the rc tag, merge with a merge
   commit.
6. Tag `vX.Y.Z` on `main`; publish the stable release.
7. Merge `main` back into `dev` (or reset `dev` to `main` for the next train).

## What the installer already supports

- Versioned and `latest` URLs (`install.sh:199-203`), `--local-tarball`
  (`:150`) for offline/fixture installs, and `THD75_RELEASE_BASE` for mirrors.
- SHA-256 verified before extraction (`:217-220`), unsafe-path rejection,
  single-top-level-directory check, executable `scripts/bootstrap.sh` (`:223-235`).
- Refuses an existing install path — testers use a fresh `--prefix` or uninstall
  first.

## Gaps to close (separate changes, not part of this proposal)

1. **PR CI**: a `push`/`pull_request` workflow running `make check` and
   `make test-installer`. Today checks run only on tags
   (`.github/workflows/release.yml:3-6`).
2. **Build identity** as described above.
3. **Protection**: rulesets on `main` and `dev` (require a PR, block force-push
   and deletion); `main` stays the default branch.

## Testing from the repository, not locally

Fresh host, published candidate:

```bash
curl -fsSL https://github.com/dennis-kf0rlx/thd75-web-console/releases/download/v0.2.0-rc.1/install.sh -o thd75-install.sh
bash thd75-install.sh --check --no-browser --prefix ~/thd75-rc1
```

Or a clean clone of the candidate tag:

```bash
git clone --branch v0.2.0-rc.1 --depth 1 \
  https://github.com/dennis-kf0rlx/thd75-web-console.git ~/thd75-rc1
cd ~/thd75-rc1 && ./scripts/bootstrap.sh --check
```

Never test from a dirty working tree; the point of the channel is that the
artifact under test is reproducible and identifiable.

## Note on the local fixture builder

`scripts/build-release.sh` is for the installer test loop only: it builds a
`latest/download` fixture with `D75_TEST_VERSION` (`scripts/build-release.sh:7`)
and never produces a hardware candidate. Candidates come from rc tags.
