# Silence OS contributor guidance

## Project and repository layout

Silence OS is a Yocto-based Linux distribution intended for a Raspberry Pi Zero WH with Wi-Fi and a HiFiBerry DAC+ Zero. The root repository is the orchestrator: it contains source synchronization, the build container, `build/conf/bblayers.conf`, and project-wide documentation.

Product metadata lives in `sources/meta-silence`, which is a **separate Git repository** ignored by the root repository. Poky, meta-openembedded, and meta-raspberrypi are also independent checkouts under `sources/`. Do not treat files in those checkouts as root-repository files.

- `sync.sh` and `tools/layers-mngt/*.yml`: select layer branches or commit pins.
- `build/conf/bblayers.conf`: configure the layers supplied to BitBake.
- `build/conf/local.conf`: local, ignored configuration; inspect it without exposing credentials.
- `docker/`: container and build-environment entry points.
- `docs/architecture/`: canonical project architecture, layer, versioning, and build documentation.
- `sources/meta-silence/docs/ai/`: canonical product-layer recipe and image documentation.

Always inspect the actual metadata, effective BitBake configuration, and nested Git state before relying on documentation. Documentation is not proof that parsing, a build, or hardware behavior succeeded.

## Development rules

- Check `git status --short --branch` in the root and in every affected nested repository before editing. Keep changes in the repository that owns them.
- Put product behavior in `sources/meta-silence`; use a properly named `.bbappend` instead of modifying upstream layers when an append is appropriate.
- Match append filenames to the upstream recipe and inspect the applicable upstream version before changing wildcard appends or task behavior.
- Keep source revisions intentional. Do not silently replace pinned `SRCREV` values or describe `${AUTOREV}` and moving branches as reproducible.
- Keep patches and support files with their recipe. Inspect patch context against the fetched source, especially for custom `do_patch` tasks and submodules.
- Keep `DEPENDS` (build time), `RDEPENDS` (runtime), and image/package-group membership distinct.
- Treat machine, kernel, device-tree, SPI, audio, and boot changes as hardware-impacting. Determine all affected machines and images before editing.
- Keep Wi-Fi passphrases, service tokens, and other credentials out of committed metadata, documentation, diffs, and logs. Generated configuration containing them is sensitive.
- Do not hand-edit generated `build/tmp`, caches, sstate, buildhistory, or download contents.

## Versions and validation

Distinguish the Yocto release, the Poky checkout/version, the Silence OS `DISTRO_VERSION`, synchronization playbook revisions, recipe `SRCREV` values, and effective local configuration. See `docs/architecture/versioning.md` for the canonical checklist.

`include` is optional in BitBake; `require` is mandatory. Do not report a parsing failure merely because an included file is absent. Inspect `BBPATH` and the effective configuration to determine whether expected settings are supplied elsewhere.

No project test suite or universally verified validation command is documented. Use only checks available and authorized for the task, and report exactly which checks ran. Do not launch a full build unless requested. Never claim parsing, packaging, build, boot, or hardware validation that was not performed.

Before a change, identify the affected component, trace its dependencies and image membership, inspect local and nested Git changes, and describe the modification strategy. After a change, run available consistency checks, update the relevant canonical documentation, and record unperformed build and device checks.
