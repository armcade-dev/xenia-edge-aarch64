# Xenia Edge for Linux aarch64

Unofficial Linux aarch64 AppImages of [Xenia Edge](https://github.com/has207/xenia-edge), built for
[Armcade](https://armcade.dev). Upstream builds and runs on aarch64 Linux but does not publish builds for it.

**Report problems here, not upstream.**

## How it works

[`build.yml`](.github/workflows/build.yml) runs every Monday, takes upstream's latest release, builds it on an arm64
runner with upstream's own Linux build steps and publishes it here under the same tag, as
`xenia_edge_<tag>_linux_aarch64.AppImage`. Releases already published are skipped.

To build now, or a given tag: Actions → Build → Run workflow (`force` replaces an existing release).

`patches/*.patch`, if any, are applied with `git apply` before building. There are none: the build is upstream's code.

## License

The AppImages are Xenia Edge, under its [BSD license](https://github.com/has207/xenia-edge/blob/edge/LICENSE),
shipped with each release.
