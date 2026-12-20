# Version and revision identification

Silence OS has no single version number that describes the whole workspace. Record each of the following independently when reproducing or validating a build.

| Concept | Authoritative source | What to record |
|---|---|---|
| Yocto release | Layer `LAYERSERIES_COMPAT`/`LAYERSERIES_CORENAMES` metadata and the official Yocto release documentation | Release name/codename and support status |
| Poky checkout | `sources/poky` Git state and `sources/poky/meta-poky/conf/distro/poky.conf` | Commit, `git describe` output, and Poky `DISTRO_VERSION` |
| Silence OS version | `sources/meta-silence/conf/distro/silence.conf` | Product `DISTRO_VERSION`, independently of the Poky version |
| Layer synchronization | The selected `tools/layers-mngt/*.yml` playbook and each nested Git checkout | Playbook name, pinned commits or moving branches, and actual checked-out commits |
| Application sources | Each recipe's `SRC_URI`, `SRCREV`, and possible `${AUTOREV}` | Exact source revisions, including submodule implications |
| Effective build configuration | Ignored `build/conf/local.conf` and, when authorized, `bitbake -e` | Non-sensitive `MACHINE`, `DISTRO`, and relevant effective settings |

Useful read-only inspection commands include:

```sh
git -C sources/poky status --short --branch
git -C sources/poky rev-parse HEAD
git -C sources/poky describe --tags --always --dirty
git -C sources/meta-silence status --short --branch
git -C sources/meta-silence rev-parse HEAD
```

Do not expose Wi-Fi credentials, service tokens, or other private values when collecting configuration evidence. A synchronization pin, a recipe `SRCREV`, a Poky point release, and the Silence OS product version are not interchangeable.

## Official Yocto lifecycle reference

Checked on 2026-12-20 against the [official Yocto release process](https://docs.yoctoproject.org/ref-manual/release-process.html):

- Yocto Project 5.0 (Scarthgap), released in April 2024, is an LTS release supported until April 2028.
- Yocto Project 6.0 (Wrynose), released in May 2026, is supported until April 2030.

This lifecycle information does not imply that Silence OS has migrated between releases. Consult the [Scarthgap migration guide](https://docs.yoctoproject.org/scarthgap/migration-guides/migration-5.0.html) and the actual layer metadata before changing release compatibility.

Checkout-specific values belong in a dated validation report, not in this durable checklist.
