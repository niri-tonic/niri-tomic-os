# AGENTS.md

## Project overview

**Niri Tonic OS** (image/repo name: `niri-tomic-os`, hostname: `niritonicos`) is a personal immutable Fedora Atomic desktop image built with [BlueBuild](https://blue-build.org) on top of the Fedora OSTree Desktops `base-atomic` base image (Fedora 45, see `recipes/recipe.yml`). It provides a Niri Wayland session with Dank Material Shell (DMS / Dank Linux), `greetd` + `dms-greeter`, and a Nord theme.

Fedora 45 uses the production recipe and the explicit `release.yaml` workflow, including `recipes/modules/fedora45.yml` for greetd's PAM dependency. The separate candidate recipe and workflow have been removed. See `docs/fedora45-migration.md` for migration and rollback, and `docs/release-ci.md` for CI operations.

The build is fully declarative: the image is described by `recipes/recipe.yml` + `recipes/modules/*.yml` (BlueBuild modules) and static files under `files/system/` (copied verbatim to `/`). There are no imperative build scripts in this repository.

User-side configuration (dotfiles, shell, personal tooling) is NOT part of this image: `chezmoi-first-init.timer` schedules it after the first graphical login through `chezmoi-first-init.service` using <https://github.com/tdesaules/chez-moi>. Initialization retries on later sessions until chezmoi writes `~/.local/state/chezmoi/bootstrap-complete`; automatic Topgrade updates require that marker.

## Repository map

- `recipes/recipe.yml` — main recipe: base image, Fedora version, platforms, module list
- `recipes/modules/` — BlueBuild modules:
  - `dnf.yml` — Fedora, Terra, and Dank Linux package install/remove configuration
  - `files.yml` — copies `files/system` to `/`
  - `systemd.yml` — enabled system and user units
  - `initramfs.yml`, `os-release.yml`, `signing.yml`
- `files/system/` — static files merged into the image:
  - `etc/niri/config.kdl` — Niri compositor configuration (KDL syntax)
  - `etc/greetd/config.toml` — greeter configuration
  - `etc/dms/`, `etc/topgrade/`, `etc/wireplumber/`, `etc/sudoers.d/`
  - `usr/lib/systemd/{system,user}/` — unit files
  - `usr/lib/tmpfiles.d/`, `usr/lib/sysusers.d/`, `usr/lib/firmware/`
  - `usr/share/{backgrounds,fonts,icons,applications}/` — assets
- `.github/workflows/` — CI pipelines (image + ISOs)
- `cosign.pub` — image signing public key (the private key exists only in CI secrets)

## Build & validation

There is no application test suite. CI builds and qualifies exact native images
using published Atomic composites. The installer job qualifies AMD64 media
against the tested native archive.

- Local build (requires podman/docker and the BlueBuild CLI), from the repo root:

  ```bash
  bluebuild build recipe.yml
  ```

- `development.yaml` checks branch and tag pushes and publishes only from validated tags. `release.yaml` prepares release refs manually from `main`. `maintenance.yaml` handles dependency updates, external links and advisory rescans independently.
- Use scoped commits. The Atomic planner validates each commit against its own paths: `os` for files and recipes, `ci` for workflows, `deps` for dependency updates and `docs` for documentation. Split unrelated paths.
- After editing a Niri KDL config, check syntax against the Niri docs: <https://niri-wm.github.io/niri/>. `dms-greeter` also parses this file (`-C /etc/niri/config.kdl`), so a syntax error breaks the greeter too.
- For BlueBuild module schemas, refer to <https://blue-build.org/> before adding or editing modules.

## Conventions

- Naming: the OS is called **Niri Tonic OS** / `niri-tonic-os`; the image and repository are named `niri-tomic-os`.
- Comments and commit messages must be in English.
- Follow the existing style of each file type: YAML (recipes/modules), KDL (Niri), TOML (greetd, topgrade), systemd unit syntax, JSON (DMS theme).
- Theme is **Nord**: keep colors consistent with `files/system/etc/dms/themes/nord/theme.json` and the Niri config (e.g. `#81a1c1` focus, `#bf616a` urgent).
- The image is built for both `linux/amd64` and `linux/arm64`: never add architecture-specific packages or repos without verifying arm64 availability.
- Immutable-image friendly changes only: prefer `/etc` files, systemd units, `tmpfiles.d`/`sysusers.d` over anything assuming runtime mutation. User-level changes belong in the chezmoi repository, not here.
- Packages are intentionally removed in `dnf.yml` (`flatpak`, `firefox`, `nano`) and firmware updates are intentionally disabled in topgrade (`disable = ["firmware"]`); do not reintroduce them without being asked.
- Weak dependencies are disabled (`install-weak-deps: false`): if a package needs an extra dependency, add it explicitly.
- COPR repositories prune old builds, so stable Dank packages float in `dnf.yml`; Niri comes from Fedora. Verify package availability and compatibility on both `x86_64` and `aarch64` before changing repositories or package names.

## Common tasks

- Add/remove a package: edit `recipes/modules/dnf.yml`.
- Add a file to the image: place it under `files/system/` mirroring its target path (it is copied to `/` by `recipes/modules/files.yml`).
- Add a systemd user unit: drop the unit in `files/system/usr/lib/systemd/user/` AND enable it in `recipes/modules/systemd.yml`.
- Change Niri behavior: edit `files/system/etc/niri/config.kdl` (binds, layout, window rules, input).

## Security

- Never commit signing material: `cosign.key` / `cosign.private` are git-ignored for a reason; only `cosign.pub` belongs in the repo.
- `%wheel` has passwordless sudo by design (`files/system/etc/sudoers.d/wheel-nopasswd`); keep this in mind when reviewing privilege-related changes.

## CI notes

- Actions are pinned to the published `tdesaules/github-actions` catalog. The Atomic BuildKit action has an explicitly approved runner-socket exception; Lorax has a separate same-image privileged-worker exception. Do not extend either to unrelated operations.
- OS images support AMD64 and ARM64; installer output supports AMD64 only. OS and installer are published to GHCR with immutable references in release evidence.
- Use organization `BOT_APP_ID` / `BOT_APP_PRIVATE_KEY` for job-local App tokens and `SIGNING_SECRET` for Cosign. Security findings/errors remain advisory; construction, functional qualification and artifact integrity remain blocking.
- Dispatch `release` from `main` without inputs. Versions follow Conventional Commits. See `docs/release-ci.md` for retries and retention.
