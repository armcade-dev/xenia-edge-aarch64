# Xenia Edge for Linux aarch64

Unofficial Linux aarch64 AppImages of [Xenia Edge](https://github.com/has207/xenia-edge), built for
[Armcade](https://armcade.dev). Upstream builds and runs on aarch64 Linux but does not publish builds for it.

**Report problems here, not upstream.**

## Why

Armcade installs each emulator as an AppImage for the device's architecture, aarch64 first. For the Xbox 360, Xenia
Edge is the only option that fits: it has an ARM64 JIT and runs on aarch64 Linux, but its maintainer does not want to
support that target and declined to publish builds for it ([#205](https://github.com/has207/xenia-edge/pull/205),
[#232](https://github.com/has207/xenia-edge/pull/232), [#271](https://github.com/has207/xenia-edge/issues/271)).
Its Android forks ([XenDroid](https://github.com/rfandango/XenDroid),
[Xendroid+](https://github.com/phforner0/Xendroid-Plus)) are tuned for the same GPUs, but are Android apps.

So this repository builds upstream's releases unchanged, instead of keeping a fork in sync.

## How it works

[`build.yml`](.github/workflows/build.yml) runs every Monday, takes upstream's latest release, builds it on an arm64
runner with upstream's own Linux build steps and publishes it here under the same tag, as
`xenia_edge_<tag>_linux_aarch64.AppImage`. Releases already published are skipped.

The host code is compiled for ARMv8.2-A (`-march=armv8.2-a+rcpc+dotprod+fp16`): every handheld able to run Xbox 360
games has it (Snapdragon 845 and later, RK3588), and its atomics are inline LSE instructions. ARMv8.0 cores (Cortex-A53,
A72) are left out.

To build now, or a given tag: Actions → Build → Run workflow (`force` replaces an existing release). `march` builds a
variant for another CPU (`armv8-a`, to compare on a device): an artifact of the run, never published. Each run's
summary counts how the host code does its atomics, through calls choosing them at run time or inline (LSE).

`patches/*.patch` are applied with `git apply` before building; a patch that no longer applies fails the build, so a
new release is never published without it. There is one: the About dialog says the build is this unofficial one and
where to report its problems. Otherwise the build is upstream's code.

The run also re-enables the workflow, since GitHub disables scheduled workflows after 60 days without activity.

## License

This repository is under the [BSD 3-Clause license](LICENSE). The AppImages are Xenia Edge, under its own
[BSD license](https://github.com/has207/xenia-edge/blob/edge/LICENSE), shipped with each release.
