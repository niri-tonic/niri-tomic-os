# Explicit OS and installer releases

The workflows use the [1.21.0 catalog](https://github.com/tdesaules/github-actions/releases/tag/1.21.0)
at `a17c97fd26a28e0300be1e4e3412fcbcef0530a8`.
The first finalized OS release is
[1.0.2](https://github.com/niri-tonic/niri-tomic-os/releases/tag/1.0.2).
Its [pilot guide](pilot-fedora45-1.0.2.md) records the exact published digests.

## Observed activation results

- Native OS construction and userspace qualification passed on both architectures
  in [run 43949628860](https://github.com/niri-tonic/niri-tomic-os/actions/runs/43949628860).
  BlueBuild rendering must set `BB_BUILD_DRIVER=docker` for BuildKit mount syntax.
- Organization App token creation and Renovate dependency extraction passed in
  [dry-run 43949205855](https://github.com/niri-tonic/niri-tomic-os/actions/runs/43949205855).
  The old documentation links that failed maintenance were subsequently corrected.
- First release preparation
  [43953653795](https://github.com/niri-tonic/niri-tomic-os/actions/runs/43953653795)
  passed OS/installer construction and qualification, then failed while publishing
  the multi-platform index because Skopeo requested a format conversion under
  `--preserve-digests`. The release was not finalized. Catalog 1.8.0 declares the
  zstd capability annotation before hashing its new index, preserving exact
  native artifacts.
- Direct image-source Syft scanning exhausted memory before cataloging. Errors
  remain advisory and are recorded as failures. A complete extracted-rootfs scan
  passed locally at a 7 GiB scan limit with identical filesystem package/file
  coverage. The new dedicated `oci/new-atomic-sbom` action verifies native
  manifest and layer hashes, unpacks without running the target OS, and requires
  coverage of the installed RPM inventory before exposing the SBOM.
- Corrected maintenance
  [44011407312](https://github.com/niri-tonic/niri-tomic-os/actions/runs/44011407312)
  passed App authentication, Renovate dry-run, links, complete SBOM generation and
  Grype for both architectures. Scanner RSS was 1.662 GiB/1.726 GiB; RPM coverage
  was 1,559/1,559 and 1,548/1,548. The original summary's 32 MiB input cap rejected
  the complete SBOMs; the raw artifacts and scanner outcomes remained valid.
  Catalog 1.8.1 fixes this summary limit with bounded streaming validation.
- Preparation
  [44025291332](https://github.com/niri-tonic/niri-tomic-os/actions/runs/44025291332)
  and tag verification
  [44030839334](https://github.com/niri-tonic/niri-tomic-os/actions/runs/44030839334)
  finalized 1.0.2. Earlier 1.0.0/1.0.1 tags remain immutable records of preparations
  whose tag lint failed; they were not moved to repair generated changelogs.
- Anonymous full ISO download, all three payload checksums, and both OCI
  signatures were independently verified for 1.0.2.
- Attempt 2 of tag run `44030839334` reran the publication job successfully,
  downloading `qualified-os-amd64-44030839334-1` and
  `qualified-os-arm64-44030839334-1` by their original artifact IDs. The annotated
  tag object, GitHub Release ID/body and exact `:45`/`:latest` index remained
  unchanged. This verifies an actual partial retry, not only a mock fixture.
- Final maintenance
  [44042546880](https://github.com/niri-tonic/niri-tomic-os/actions/runs/44042546880)
  passed on the exact 1.0.2 native manifests, including complete SBOMs, Grype and
  the corrected summaries. Downloaded SBOM checksums matched their bindings.
  AMD64 covered 1,559/1,559 installed RPMs at 1.711 GiB scanner RSS; ARM64 covered
  1,548/1,548 at 1.682 GiB. Grype reported 18 Critical/199 High matches on AMD64
  and 18 Critical/181 High on ARM64. Successful scanning is not vulnerability
  clearance; findings remain in the advisory artifacts.
- The final consumer code also passed native development CI in
  [44042547743](https://github.com/niri-tonic/niri-tomic-os/actions/runs/44042547743).

## Development

`development.yaml` validates commit scopes and workflow dependencies. Branches
select work from the net push diff; `main` and tags lint all tracked inputs.
Local links are checked offline using `lychee-offline.toml`. A new branch uses
the merge base with `main`. A missing nonzero push base fails validation.

The `os` job builds and tests the exact archive on each native architecture.
After both succeed, `iso` downloads the tested AMD64 archive and checks the
installer and its embedded OCI manifests. Branch runs cannot publish.

## Release preparation and tag verification

From `main`, dispatch **release** with no inputs. Versions follow Conventional
Commits: features are minor, fixes/performance changes patch, breaking changes
major. A routine-only change is a successful no-op.

Preparation uses a job-local App token to atomically advance `main` with a
changelog-only commit and create the annotated version tag.

The tag push starts fresh OS and installer qualification. `publish` verifies
the receipts, publishes the tested artifacts to GHCR and promotes `:45` and
`:latest` only for the newest stable version. `release` independently verifies
the immutable references and attaches evidence to the GitHub Release.

Use `release-evidence.json` from the GitHub Release for current digests and
checksums. `.github/atomic-release.json` records the historical 1.1.1 release.

## Maintenance and credentials

Dispatch **maintenance** on `main` without inputs to test App access and
Renovate extraction. Scheduled maintenance performs real dependency updates.
Only maintenance checks external links, using `lychee.toml`. Fedora remains
constrained to version 45 in Renovate.

The organization must expose `BOT_APP_ID` and `BOT_APP_PRIVATE_KEY` to this
repository and install the App with the required repository permissions.
Each job creates and revokes its own scoped installation token. `SIGNING_SECRET`
is passed only to Cosign's environment; it is never included in artifacts.

The former installer gist and ttl.sh publication are retired. Their old
repository variables and `GIST_TOKEN` are not consumed by these workflows.

## Evidence and retries

Qualified OS and installer transfers expire after seven days. Native OS
security reports are retained for 90 days and maintenance reports for 30 days.
Failed-job reruns may reuse successful producer artifacts only from the same
workflow run, source and compatible attempt. Missing or expired required
artifacts require rerunning their producers. Publication failures are blocking.

Security scans and signatures are advisory. Reports distinguish errors,
skipped operations, findings and successful verification rather than treating
missing evidence as clean or signed.

Media qualification reports `boot_tested: false`: it checks the ISO and embedded
OS, not a VM installation. The separately observed BIOS/UEFI installation and
greetd/Niri startup results are in the
[Fedora 45 audit](audit-2026-11-15.md). Secure Boot, real user login, keyring
migration and physical GPU behavior still require pilot checks.
