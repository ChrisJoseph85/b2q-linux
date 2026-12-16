# b2q-linux

Mainline Linux kernel support for the Samsung Galaxy Z Flip3 (SM-F711B, SM8350 "b2q"),
built for a headless Linux + Alpine rootfs setup.

- **Upstream base:** torvalds/linux commit `d74658b96e25068f71203c4be3d2c2c827f8b10c`
- **Patch:** `patch/b2q-support.patch` (b2q board DTS, reserved-memory carve-outs, DTB Makefile entry)
- **Config:** `config/arm64-b2q.config` (authoritative `.config` for the arm64 build)

The DTS describes the phone as a headless server: UFS storage, USB peripheral
(gadget), RTC/keys, panel resets held low, ramoops for panic capture.

## Building in CI

Push to this repo (or run the workflow manually). `.github/workflows/build.yml`
downloads the exact upstream commit from codeload, applies the patch and the
config, cross-compiles on Ubuntu, and uploads `Image`, the b2q DTB and modules as
artifacts.

## Building locally

```sh
git clone --depth 1 https://github.com/torvalds/linux  # or fetch the commit tarball
cd linux && git checkout d74658b96e25068f71203c4be3d2c2c827f8b10c
patch -p1 < ../patch/b2q-support.patch
cp ../config/arm64-b2q.config .config
make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- -j$(nproc) Image modules
make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- qcom/sm8350-samsung-b2q.dtb
```
