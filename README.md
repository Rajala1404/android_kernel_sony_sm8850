# Sony SM8850 kernel platform (pdx267)

Qualcomm "soc-repo" Kleaf platform for the Sony Xperia 1 VIII (pdx267,
SM8850 "canoe"), set up for LineageOS' Kleaf kernel build.

| | |
| --- | --- |
| Source | Sony's 73.1.A.2.74 source archive, as published in [exstrim401/android_kernel_sony_sm8850-platform](https://github.com/exstrim401/android_kernel_sony_sm8850-platform) |
| Build changes | LineageOS' changes to the same Qualcomm platform ([LineageOS/android_kernel_qcom_sm8850](https://github.com/LineageOS/android_kernel_qcom_sm8850), `lineage-24.0`) |
| Kernel | AOSP `android16-6.12` GKI from LineageOS' `kernel-6.12` manifest snippet |
| Workspace path | `kernel/platform/kernel-6.12/vendor/sony/sm8850` |

## Workspace

This repository is one of three that sit next to each other in the 6.12
kernel workspace:

| Path | Repository |
| --- | --- |
| `vendor/sony/sm8850` | this platform |
| `vendor/sony/sm8850-modules` | techpacks and Sony external modules |
| `vendor/sony/sm8850-devicetrees` | Qualcomm/Sony device trees, and the phone's device trees from its firmware |

`common`, `build/kernel`, the toolchains and the other prebuilts come from
LineageOS' `kernel-6.12` snippet. Unlike exstrim401's workspace, AOSP
`build/kernel` is used unchanged.

## Targets

| Target | Used by | Output |
| --- | --- | --- |
| `canoe_perf_dist` | `vendor/lineage/build/tasks/kernel.mk` | `Image`, `dtb.img`, `dtbo.img`, every module at the top level, `system_dlkm.modules.load` |
| `canoe_perf_uapi_headers_dist` | `generated_kernel_includes` in `vendor/lineage/build/soong` | `kernel-uapi-headers.tar.gz` |

The device tree selects them with:

```make
TARGET_KERNEL_PLATFORM_TARGET := canoe_perf
TARGET_KERNEL_SOURCE := vendor/sony/sm8850
TARGET_KERNEL_UNSAFE_DDK_HEADERS := true
TARGET_KERNEL_VERSION := 6.12
TARGET_KERNEL_BAZEL_FLAGS := --define=CONFIG_WONDER_SUPPORT=y
```

The last line makes qcacld-3.0 build the wondertap interface that `wonder.ko`
needs, as in the stock kernel.

To build the dist by hand the way `kernel.mk` does, from
`kernel/platform/kernel-6.12`:

```sh
./tools/bazel run --experimental_convenience_symlinks=ignore --cpu=arm64 \
    --//build/kernel/kleaf:allow_ddk_unsafe_headers \
    --define=CONFIG_WONDER_SUPPORT=y \
    //vendor/sony/sm8850:canoe_perf_dist -- --destdir=$PWD/out/dist
```

`kernel.mk` also passes `--repo_manifest` and `--config=stamp`.

## Changes on top of the Sony source

From LineageOS (generic SM8850 platform):

- `build: bazel: Don't hardcode path to current repo`. Ported, because this
  tree lives at `vendor/sony/sm8850` instead of `soc-repo`.
- `build: bazel: Append unsafe headers to DDK modules if allowed`
- `build: bazel: Fix GKI module packaging`
- `build: bazel: Populate techpack module packaging rules`
- `build: Include techpack UAPI headers in the headers dist`
- `BUILD: DDK: copy_to_dist to pkg_install`

These were cherry-picked with three-way merges. Where LineageOS' context
depended on newer Qualcomm code that this tree does not have (the DDK
library registry and custom DTBO images), only LineageOS' own change was
kept.

Specific to this tree:

- `kleaf: Package the Sony techpack modules`: `soc_repo_path.bzl` and the
  module list in `kleaf-scripts/techpack_modules.bzl`.
- `kleaf: Use a package-relative label for the signing key config`
- `build.config.msm.common: Restore DTB_DIR`
- `Remove the standalone lineage dist package`: exstrim401's `lineage/`
  package is replaced by `canoe_perf_dist`.
- `Restore FELS and the MMC error logger`: exstrim401 removed Sony's FELS
  (Fatal Error Logging System) module, which `battchg_ext`, the MMC error
  logger and the stock module dependencies expect. The sources are Sony's.
- `kleaf: Build dtbo.img with the platform page size`: 4096 bytes, as the
  legacy `build.config.msm.common` and the stock `dtbo.img` use, instead of
  mkdtimg's default of 2048.

Not ported, because the Sony tree does not need them:

- `sound: usb: qmi: Fix teardown for secondary interrupters`: the Qualcomm
  change it fixes is not in this tree.
- `kleaf: Use SM8850 devicetrees directly`: `msm_kernel_extensions.bzl`
  already points at `//vendor/sony/sm8850-devicetrees`.

## Device trees

The `canoe` entry of `sm8850-devicetrees/qcom/platform_map.bzl` lists the
phone's own device trees, decompiled from firmware 73.1.A.2.100, because Sony
does not publish the techpack device tree sources. `dtb.img` and `dtbo.img`
of `canoe_perf_dist` hold the same trees as the firmware; see
`sm8850-devicetrees/pdx267/README.md`.
