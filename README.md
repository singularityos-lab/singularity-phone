# singularity-phone

> [!IMPORTANT]
> Report bugs and request features in the
> [Singularity Desktop tracker](https://github.com/singularityos-lab/singularity-desktop/issues/new/choose).

Phone for the [Singularity Desktop Environment](https://github.com/singularityos-lab): make and receive voice calls with the built-in modem through ModemManager.

## Requirements

- [Meson](https://mesonbuild.com/) >= 0.59
- The Foundation compiler (`foundationc`)
- [libsinty](https://github.com/singularityos-lab/libsinty) and [sit](https://github.com/singularityos-lab/sit), next to this repository in `libsinty-own`

## Build & Install

```sh
meson setup build
meson compile -C build
meson install -C build
```

`-Dfoundation_binary=PATH` installs a program that was built before.
`-Dlegacy_vala=true` builds the former Vala implementation in `legacy/`.

## License

GPL-3.0-only - see [LICENSE](LICENSE).
