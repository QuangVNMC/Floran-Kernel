# Floran Kernel

A GitHub Actions-based automated build workflow for Android 6.1 GKI kernels, targeting `sm8650` / `pineapple` kernel sources and their OPlus GKI configurations.

The workflow pulls the kernel source for the selected ROM, integrates KernelSU, SUSFS, Droidspaces, networking features and other components as needed, and finally packages a flashable ZIP with AnyKernel3. It can also create a GitHub Release automatically.

> [!WARNING]
> The kernel source, modules, ROM, device and firmware versions must all match. Flashing a kernel carries risks of boot failure, data loss or other unexpected issues. Verify compatibility yourself and back up your data before flashing.

## Features

- Multiple ROM kernel sources:
  - YAAP (Android 16 / 17)
  - LineageOS (Android 16 / 17)
  - crDroid (Android 16 / 17)
  - PixelOS
  - DerpFest (Android 17)
  - AOSPA (Android 17)
- Multiple root solutions:
  - KernelSU Official
  - KernelSU-Next
  - BakaSU
  - SUSFS variants of the above (some combinations)
  - No KernelSU
- Optional features:
  - NoMount VFS path-redirection subsystem built into the kernel image via its upstream `setup.sh`
  - BBR, ECN and FQ queue scheduling
  - IPSet and IPv6 NAT
  - Droidspaces container support
  - Droidspaces Extended: virtual HCI, systemd-coredump related options and Lindroid EVDI DRM
  - Docker container support (single switch, off by default; ⚠️ may bootloop some devices, see the header of `patch/docker.config`)
  - BBRv3 congestion control (GKI 6.1 backport from WildKernels)
  - TTL target support (IPv4 TTL / IPv6 HL)
  - OPLUS SDP 900 mA charging (from WildKernels)
  - Unicode Bypass Fix (kernel 6.1+, from WildKernels)
  - Kernel tuning patches: f2fs, VFS cache pressure, socket queue, scheduler, arm64 library optimizations, power management and log spam (from WildKernels)
  - Optional Clang ThinLTO and MLGO register-allocation advisor
- Built with AOSP Clang: `clang-r596125` for Android 17 sources, `clang-r563880c` for Android 16 sources
- Flashable ZIP output via AnyKernel3
- Uploads to Actions Artifacts and can create a GitHub Release automatically

## Usage

### Single build

1. Fork this repository.
2. Open the **Actions** tab of your fork.
3. Select **Build Android16 Kernel** for Android 16 kernels, or **Build Android17 Kernel** for Android 17 kernels.
4. Click **Run workflow** and fill in the grouped build parameters as needed.
5. Wait for the workflow to finish:
   - Download the ZIP from **Artifacts** on the workflow run page;
   - If `Create_Release` is enabled, download it from the repository's **Releases** page.

The workflow-dispatch inputs use readable labels and are ordered by group: source and root solution, base features and containers, WildKernels feature patches, kernel tuning patches, compiler optimizations, and output options.

### Build parameters

| Parameter | Description |
|---|---|
| `ROM_Source` | Selects the kernel source for the workflow: `YAAP`, `LineageOS`, `Crdroid` or `PixelOS` on Android 16; `YAAP`, `DerpFest`, `LineageOS`, `Crdroid` or `AOSPA` on Android 17. ROM names have no version suffix; the workflow's internal `android_version` determines the source branch and toolchain. |
| `KernelSU_Variant` | Selects the KernelSU integration, or `None` to build a non-KernelSU kernel. |
| `KernelSU_Branch` | Overrides the source branch of the selected KernelSU variant for single builds; leave empty for the default. For example, use `sync-up` for BakaSU. |
| `BakaSU_Branch` / `KernelSU_Next_Branch` | Override the branches of BakaSU and KernelSU-Next independently in matrix builds; leave empty for their defaults. |
| `Use_SUSFS_Dev` | Boolean, off by default. On uses the 6.1 `gki-android14-6.1-dev` branch; off uses the stable `gki-android14-6.1` branch. Only used by `susfs` variants. |
| `Enable_NoMount` | Integrates NoMount with its upstream automatic `setup.sh` (Method 1), verifies the integration, and writes `CONFIG_NOMOUNT=y` so NoMount is built into the `Image`. |
| `NoMount_Ref` | Branch, tag or commit passed to NoMount's `setup.sh`. Defaults to empty, which makes `setup.sh` use the latest `v*` release tag. |
| `Enable_IPSet_IPv6NAT` | Enables IPSet, IPv6 NAT and related Netfilter options. |
| `Enable_BBR_ECN` | Enables BBR, ECN and FQ. |
| `Droidspaces_Support` | `none`, `standard` or `extended`. YAAP does not receive the Droidspaces patches. |
| `Enable_Docker` | ⚠️ DANGER: appends the single `patch/docker.config` fragment (namespaces / cgroup v2 / USER_NS / overlay / btrfs); may bootloop some devices. |
| `Enable_BBRv3` | Applies `patch/bbrv3_android14-6.1.patch` (WildKernels' BBRv3 backport for android14-6.1, including TCP PLB) and writes `CONFIG_TCP_CONG_ADVANCED=y` / `CONFIG_TCP_CONG_BBR3=y`. Can be used together with `Enable_BBR_ECN`. |
| `Enable_TTL` | Appends `CONFIG_IP_NF_TARGET_TTL` / `CONFIG_IP6_NF_TARGET_HL` / `CONFIG_IP6_NF_MATCH_HL`. No patch file needed. |
| `Enable_SDP900mA` | Applies `patch/oplus_sdp_900ma.patch`: an early_initcall updates the live device tree so the OPLUS charger module raises USB SDP input current from 500 mA to 900 mA (supports both V1 and V2 charger frameworks). |
| `Enable_UnicodeFix` | Applies `patch/unicode_bypass_fix_6.1+.patch`, fixing Unicode normalization handling in `fs/unicode/utf8-norm.c`. |
| `Enable_F2FS_Tweaks` | f2fs congestion timeout 20 ms → 6 ms, min fsync blocks 8 → 20, GC urgent sleep 500 → 50 ms, and VFS cache pressure 100 → 50. |
| `Enable_Net_Tweaks` | Raises the default socket queue from 256 to 1024 packets. |
| `Enable_Sched_Tweaks` | Scheduler scan-order fix plus DynamIQ-aware `CACHE_HOT_BUDDY` tuning. |
| `Enable_Lib_Tweaks` | Faster `int_sqrt`, 16-byte aligned `clear_page`, optimized `memcmp` and prefetching `memcpy`/`memmove`. |
| `Enable_Power_Tweaks` | Shorter alarmtimer wakeup margin, fewer s2idle wake attempts, less frequent PCI PME polling. |
| `Enable_LogSpam_Fix` | Drops healthd/logd/dashd `/dev/kmsg` spam and lowers IRQ-affinity warnings to debug level. |
| `Enable_ThinLTO` | Builds with Clang ThinLTO. Slower and needs more RAM/disk; the build fails if the toolchain/config rejects ThinLTO. |
| `Enable_MLGO` | Enables LLVM's MLGO register-allocation advisor (`-mllvm -regalloc-enable-advisor=release`). The build probes the toolchain first and fails clearly if unsupported. |
| `Kernel_Name` | Sets an additional kernel version name. The script adds the `-` prefix automatically. |
| `Create_Release` | Whether to create and upload a GitHub Release after a successful build. |
| `Release_Version` | Matrix build only: release version suffix; leave empty to use the date. |

## Telegram build notifications

Add the following under **Settings → Secrets and variables → Actions → New repository secret** in the GitHub repository:

- `TELEGRAM_BOT_TOKEN`: Bot token created by @BotFather.
- `TELEGRAM_CHAT_ID`: Numeric chat ID of the target group. Add the bot to the group and allow it to post. For a private supergroup message link such as `https://t.me/c/1234567890/42`, the chat ID is `-1001234567890`; use a message link from the target group, not an invite link or the bot ID.
- `TELEGRAM_MESSAGE_THREAD_ID`: Optional; the default topic ID is `8`. Set the corresponding message thread ID to send to another topic.

Only [Matrix Build](.github/workflows/matrixbuild.yml) sends a message after the build and release finish. The `Notify Telegram` job groups the results of each ROM and KernelSU combination and the feature support into two collapsible blockquotes. Click the build number to view the logs; when the release succeeds, use the `Download: GitHub Release` link to open the download page. The notification is skipped when the bot token or chat ID is not configured, and a notification failure does not change the kernel build result.

The YAAP support version comes from the date (`YYYYMMDD`) in the newest ZIP filename in [YAAP's waffle OTA manifest](https://github.com/yaap/ota-info/blob/full-signed-1/waffle/waffle.json) at notification time. If it cannot be retrieved, it shows "Not available yet" and the rest of the message is still sent. This date is for version reference only and does not mean compatibility testing has passed.

## ROM sources and branches

Single-build workflows use the following upstreams and branches.

The matrix workflow builds `YAAP-17`, `Crdroid-17` and `LineageOS`. YAAP-17 and Crdroid-17 use the Android 17 `clang-r596125`; LineageOS uses the Android 16 `clang-r563880c`. YAAP-17 skips Droidspaces and the generic performance tweaks. AOSPA (Android 17) and crDroid (Android 16) remain available through the single-build workflow.

Android 17 Clang toolchain artifact: [`clang-r596125.tar.gz`](https://github.com/AkiHaza/Floran-Kernel/releases/download/toolchain-r596125/linux-x86-refs_heads_android17-release-clang-r596125.tar.gz)

| Android version | ROM source | Kernel repo / branch | Modules repo / branch |
|---|---|---|---|
| 16 | YAAP | [`AkiHaza/android_kernel_oneplus_sm8650`](https://github.com/AkiHaza/android_kernel_oneplus_sm8650) / `sixteen` | [`AkiHaza/android_kernel_oneplus_sm8650-modules`](https://github.com/AkiHaza/android_kernel_oneplus_sm8650-modules) / `sixteen` |
| 17 | YAAP | [`AkiHaza/android_kernel_oneplus_sm8650`](https://github.com/AkiHaza/android_kernel_oneplus_sm8650) / `seventeen` | [`AkiHaza/android_kernel_oneplus_sm8650-modules`](https://github.com/AkiHaza/android_kernel_oneplus_sm8650-modules) / `seventeen` |
| 16 | LineageOS | [`LineageOS/android_kernel_oneplus_sm8650`](https://github.com/LineageOS/android_kernel_oneplus_sm8650) / `lineage-23.2` | [`LineageOS/android_kernel_oneplus_sm8650-modules`](https://github.com/LineageOS/android_kernel_oneplus_sm8650-modules) / `lineage-23.2` |
| 17 | LineageOS | [`LineageOS/android_kernel_oneplus_sm8650`](https://github.com/LineageOS/android_kernel_oneplus_sm8650) / `lineage-24.0` | [`LineageOS/android_kernel_oneplus_sm8650-modules`](https://github.com/LineageOS/android_kernel_oneplus_sm8650-modules) / `lineage-24.0` |
| 16 | Crdroid | [`crdroidandroid/android_kernel_oneplus_sm8650`](https://github.com/crdroidandroid/android_kernel_oneplus_sm8650) / `16.0` | [`crdroidandroid/android_kernel_oneplus_sm8650-modules`](https://github.com/crdroidandroid/android_kernel_oneplus_sm8650-modules) / `16.0` |
| 17 | Crdroid | [`crdroidandroid/android_kernel_oneplus_sm8650`](https://github.com/crdroidandroid/android_kernel_oneplus_sm8650) / `17.0` | [`crdroidandroid/android_kernel_oneplus_sm8650-modules`](https://github.com/crdroidandroid/android_kernel_oneplus_sm8650-modules) / `17.0` |
| 16 | PixelOS | [`PixelOS-Devices/android_kernel_oneplus_sm8650`](https://github.com/PixelOS-Devices/android_kernel_oneplus_sm8650) / `sixteen-qpr2` | [`PixelOS-Devices/android_kernel_oneplus_sm8650-modules`](https://github.com/PixelOS-Devices/android_kernel_oneplus_sm8650-modules) / `sixteen-qpr2` |
| 17 | DerpFest | [`ppanzenboeck/android_kernel_oneplus_sm8650`](https://github.com/ppanzenboeck/android_kernel_oneplus_sm8650) / `lineage-23.2` | [`ppanzenboeck/android_kernel_oneplus_sm8650-modules`](https://github.com/ppanzenboeck/android_kernel_oneplus_sm8650-modules) / `derp16.2-arb` |
| 17 | AOSPA | [`AkiHaza/AOSPA_kernel_oneplus`](https://github.com/AkiHaza/AOSPA_kernel_oneplus) / `standalone` | [`AkiHaza/AOSPA_kernel_oneplus_modules`](https://github.com/AkiHaza/AOSPA_kernel_oneplus_modules) / `standalone` |

In **Build Android17 Kernel**, DerpFest, LineageOS and AOSPA can choose `standard` or `extended` Droidspaces support. YAAP ignores this option.

AOSPA's modules source lives inside the kernel tree at `sm8650/sm8650-modules`, matching the directory convention of its standalone build Makefile. When `None` is selected, the workflow removes the source's pre-existing KernelSU Kconfig/Makefile references so an uninitialized KernelSU submodule cannot break config generation; existing KernelSU source and submodule declarations are preserved. The current ZIP only replaces the kernel `Image`; it does not rebuild or replace the device's existing modules, so the module ABI must still match the corresponding ROM.

## KernelSU and SUSFS

The following KernelSU variants are available:

| Option | Contents |
|---|---|
| `KernelSU-Official` | Official KernelSU |
| `KernelSU-Official-susfs` | Official KernelSU + SUSFS |
| `KernelSU-Next` | KernelSU-Next |
| `KernelSU-Next-susfs` | KernelSU-Next + SUSFS |
| `BakaSU` | BakaSU |
| `BakaSU-susfs` | BakaSU + SUSFS |
| `None` | No KernelSU integration |

Single builds can override the branch of the chosen variant with `KernelSU_Branch`. For example, selecting `BakaSU-susfs` and setting `KernelSU_Branch=sync-up` uses BakaSU's `sync-up` branch. Matrix builds set the branches of the two variants independently with `BakaSU_Branch` and `KernelSU_Next_Branch`, so a BakaSU branch name is never applied to KernelSU-Next. When left empty, KernelSU Official and BakaSU use `main`, while KernelSU-Next uses the existing pershoot repository's `dev-susfs`. Branch input is ignored when `None` is selected.

After cloning KernelSU, the workflow first checks that the checked-out branch matches the requested branch and that the corresponding remote branch exists, and then runs that branch's `kernel/setup.sh`. The Actions log and summary record the branch and commit at clone time; the branch, commit and driver links are not re-verified after setup. KernelSU retains full commit history so version codes are calculated correctly.

When a `susfs` variant is selected, the workflow always uses the `android14-6.1` branch series from [simonpunk/susfs4ksu](https://gitlab.com/simonpunk/susfs4ksu). `Use_SUSFS_Dev` only chooses between stable and dev branches; custom branch names are not supported. The ROM's Android 16 / 17 version does not affect this choice.

| `Use_SUSFS_Dev` switch | SUSFS branch |
|---|---|
| Off / `false` (default) | `gki-android14-6.1` |
| On / `true` | `gki-android14-6.1-dev` |

For example, set `KernelSU_Branch=sync-up` plus `Use_SUSFS_Dev` in a single build, or `BakaSU_Branch=sync-up` plus `Use_SUSFS_Dev` in a matrix build. Both stable and dev use the patch file `50_add_susfs_in_gki-android14-6.1.patch`; the filename does not get a `-dev` suffix. Official and non-official SUSFS variants share the same switch.

Single builds and matrix builds both integrate SUSFS through `.github/scripts/integrate-susfs.sh`. `KernelSU-Official-susfs` also directly applies the upstream `KernelSU/10_enable_susfs_for_ksu.patch`. None of the variants additionally verify the final configuration, build artifacts or symbol tables; a successful package does not prove that every feature is active.

`.github/scripts/apply-susfs-kernel.py` checks the patch format and target paths and applies the kernel patch in a temporary directory with GNU patch's default context tolerance. The script preserves adaptations for differences in `fs/exec.c`, `clone_mnt()` (including the `MNT_UMOUNT` flag), and related declarations. If unresolved conflicts remain, the script keeps `.rej` files and stops the build without writing back the target files from the temporary directory.

The workflow attempts to apply the SUSFS optional helper patch so helpers and callers share the same `CONFIG_KSU_SUSFS_PRIORITY_UID_FILTER` switch. If this patch or the IPv6 NAT compatibility patch fails to apply, the workflow continues; subsequent compilation errors will still stop the build.

After flashing a kernel with KernelSU integrated, install the manager matching your chosen variant:

- [KernelSU](https://github.com/tiann/KernelSU)
- [KernelSU-Next](https://github.com/KernelSU-Next/KernelSU-Next)
- [BakaSU](https://github.com/Baka-SU/BakaSU)

## NoMount built-in support

Android 16, Android 17 and matrix builds all provide the `Enable_NoMount` switch, independent of the KernelSU variant and SUSFS. When enabled, the workflow downloads NoMount's upstream `kernel/setup.sh` at build time and runs it at the root of the kernel tree:

```bash
curl -fsSL https://raw.githubusercontent.com/maxsteeel/nomount/refs/heads/dev/kernel/setup.sh -o "$RUNNER_TEMP/nomount-setup.sh"
bash "$RUNNER_TEMP/nomount-setup.sh" "$NOMOUNT_REF"
```

`setup.sh` clones the NoMount repository into the kernel tree, creates the `fs/nomount` symlink to its `kernel/src`, appends `obj-$(CONFIG_NOMOUNT) += nomount/` to `fs/Makefile`, and inserts `source "fs/nomount/Kconfig"` into `fs/Kconfig`. The workflow then verifies that the symlink and both build-system entries exist and appends `CONFIG_NOMOUNT=y` to `gki_defconfig`. `NoMount_Ref` controls which branch, tag or commit of NoMount is checked out; an empty value makes the script use the latest `v*` tag. ZIP filenames append `-nomount`, and the Release notes list the NoMount status.

> [!WARNING]
> The automatic integration is network-dependent and version selection is not pinned by this repository: a new upstream tag or branch content can change what gets built. For fully reproducible/offline builds, vendor the source and use the manual method instead.

The NoMount kernel source is GPL-2.0, has explicit compatibility guards for kernel 6.1+, uses `fs_initcall`, and exports no new kernel symbols, so GKI module ABI is preserved.

> [!NOTE]
> NoMount intercepts VFS path resolution and directory iteration in RAM, while SUSFS also hooks VFS (`SUS_PATH` / `SUS_MOUNT`). Test the combination with your chosen KernelSU/SUSFS variant. To actually use NoMount after flashing, install the [NoMount metamodule](https://github.com/maxsteeel/nomount/releases) from the project's Releases; installing it over a kernel with NoMount built in is supported.

## Droidspaces container support

| Mode | Contents |
|---|---|
| `none` | No Droidspaces features added. |
| `standard` | Basic container support: PID, IPC and mount namespaces, SysV IPC, POSIX message queues, NTSync, etc. |
| `extended` | Adds virtual HCI, Lindroid EVDI DRM and related configuration on top of `standard`. |

> [!NOTE]
> Droidspaces basic and extended patches skip YAAP. Other ROMs (including DerpFest) and matrix builds continue if these patches fail to apply, so related features may be incomplete.

## WildKernels feature ports (BBRv3 / TTL / SDP / Unicode)

The following four features come from [WildKernels/kernel_patches](https://github.com/WildKernels/kernel_patches). Each has its own boolean switch and is available in both single-build workflows (Android 16 / 17) and the matrix build.

| Option | Patch | Description |
|---|---|---|
| `Enable_BBRv3` | `patch/bbrv3_android14-6.1.patch` | Backports BBRv3 to android14-6.1 (~124 KB, 16 files, adds `tcp_bbr3.c` and `tcp_plb.c`) and adds `CONFIG_TCP_CONG_BBR3=y`. Upstream declares Android KABI compliance. |
| `Enable_TTL` | none (config only) | `CONFIG_IP_NF_TARGET_TTL`, `CONFIG_IP6_NF_TARGET_HL`, `CONFIG_IP6_NF_MATCH_HL`. |
| `Enable_SDP900mA` | `patch/oplus_sdp_900ma.patch` | Adds `drivers/misc/oplus_sdp_900ma.c`, which updates the device tree's `qcom,input_current_usb_ma` (500 → 900 mA) and the V2 framework's `oplus_spec,input-power-mw` SDP slot (2500 → 4500 mW) at boot. |
| `Enable_UnicodeFix` | `patch/unicode_bypass_fix_6.1+.patch` | Fixes Unicode normalization in `fs/unicode/utf8-norm.c` to prevent path traversal / detection bypasses using non-printable Unicode code points. |

Patches are applied uniformly with `patch -p1 -F3 --forward` and checked for idempotency with `--dry-run` / `-R --dry-run`. If a patch cannot be applied, the build fails instead of silently producing a ZIP that claims the feature is enabled.

> [!WARNING]
> The BBRv3 patch modifies headers such as `include/linux/tcp.h` and `include/net/tcp.h`. Although upstream declares KABI compliance, prebuilt vendor modules that reference those structures may still face ABI risks — always verify networking and baseband on the device.
> SDP 900 mA is only meaningful on OnePlus/Oppo/Realme devices using the OPLUS charger framework; on other devices the patch safely skips its edits.

ZIP filenames append `-bbr3`, `-ttl`, `-sdp900` and `-unifix` for the enabled features.

## Kernel tuning patches

The following optional groups are adapted from [WildKernels/kernel_patches](https://github.com/WildKernels/kernel_patches) and revalidated against the sm8650 6.1 sources. Each group has its own boolean switch. Every patch is checked in reverse first, so changes already present in a ROM source (some trees already carry part of these tweaks) are skipped instead of duplicated.

| Option | Patches in `patch/tweaks/` | Effect |
|---|---|---|
| `Enable_F2FS_Tweaks` | `f2fs_reduce_congestion`, `f2fs_enlarge_min_fsync_blocks`, `reduce_gc_thread_sleep_time`, `reduce_cache_pressure` | f2fs congestion timeout 20 ms → 6 ms, min fsync blocks 8 → 20, GC urgent sleep 500 → 50 ms, and VFS cache pressure 100 → 50. |
| `Enable_Net_Tweaks` | `increase_sk_mem_packets` | Default socket queue 256 → 1024 packets (`SK_WMEM_MAX` / `SK_RMEM_MAX`, 4× memory per socket). |
| `Enable_Sched_Tweaks` | `adjust_cpu_scan_order`, `disable_cache_hot_buddy` | Idle scans start at the next CPU (upstream fix); `CACHE_HOT_BUDDY` off to leverage the DynamIQ shared unit. |
| `Enable_Lib_Tweaks` | `int_sqrt`, `clear_page_16bytes_align`, `optimise_memcmp`, `mem_opt_prefetch` | Faster integer sqrt, 16-byte aligned `clear_page`, ARM optimized-routines `memcmp`, prefetching `memcpy` / `memmove`. |
| `Enable_Power_Tweaks` | `minimise_wakeup_time`, `avoid_extra_s2idle_wake_attempts`, `reduce_pci_pme_wakeups` | Alarmtimer wakeup margin uses the real next expiry, redundant s2idle wake attempts are dropped, PCI PME polling goes from 1 s to 4 s. |
| `Enable_LogSpam_Fix` | `silence_system_logspam`, `silence_irq_cpu_logspam` | Drops healthd/logd/dashd writes to `/dev/kmsg` and lowers IRQ-affinity warnings to debug level. |

> [!NOTE]
> The patches are context-tolerant (`patch -p1 -F3`) because the supported ROM trees are not identical. A patch that neither applies nor reverses aborts the build, so a feature is never silently missing. `Enable_Power_Tweaks` also detects the alternate alarmtimer margin already used by some YAAP trees.

## LTO and MLGO

Two optional compiler-level features are available as separate booleans:

| Option | What it does |
|---|---|
| `Enable_ThinLTO` | Enables `CONFIG_LTO_CLANG_THIN` (Clang ThinLTO). The workflow writes the LTO choice into `out/.config`, runs `olddefconfig`, and fails the build if the resulting config does not contain `CONFIG_LTO_CLANG_THIN=y`. |
| `Enable_MLGO` | Probes the selected clang with a small test compile and, if supported, adds `-mllvm -regalloc-enable-advisor=release` to `KCFLAGS`. Both bundled toolchains report `+mlgo` (`clang-r596125` for Android 17, `clang-r563880c` for Android 16); the build fails clearly if a different toolchain does not. |

ThinLTO improves cross-translation-unit optimization but significantly increases compile time and RAM/disk use, so it is off by default. The sm8650 6.1 trees are known to build with ThinLTO (WildKernels uses it for these devices), and both bundled clang toolchains support it. MLGO is much cheaper: it only changes the register allocator's heuristic and does not change the kernel configuration.

> [!NOTE]
> LTO and MLGO are build-time optimizations, not runtime features. They change the generated `Image`; they do not add sysfs nodes or kernel command-line options. If the ROM loads prebuilt vendor modules, keep a stock boot image available for testing.

## Output file naming

Single-build ZIPs roughly follow:

```text
<ROM source>-A<Android version>-<KSU variant>[-dss|-dss-ext][-docker][-bbr3][-ttl][-sdp900][-unifix][-nomount][-f2fs][-net][-sched][-libopt][-power][-quiet][-lto][-mlgo]-<UTC month/day>.zip
```

Where:

- `A16` / `A17`: the Android version of the workflow; Artifacts and Releases also show it so ROMs with the same name can be distinguished.
- `dss`: Droidspaces Standard
- `dss-ext`: Droidspaces Extended
- `docker`: Docker container support enabled
- `bbr3` / `ttl` / `sdp900` / `unifix`: the corresponding WildKernels feature options
- `nomount`: NoMount built into the kernel
- `f2fs` / `net` / `sched` / `libopt` / `power` / `quiet`: the corresponding kernel tuning groups
- `lto` / `mlgo`: ThinLTO and MLGO enabled

Matrix-build ZIPs follow `<matrix ROM>-<KSU variant>[-dss|-dss-ext][-docker]<feature/tuning/LTO/MLGO tags>-Floran-<UTC month/day>.zip`.

## Local build

Main dependencies used by the workflow:

```bash
sudo apt update
sudo apt install -y \
  bc bison flex libssl-dev libelf-dev libdw-dev build-essential \
  lz4 git python3 curl dwarves cpio gcc-aarch64-linux-gnu
```

Android 17 kernels use the `clang-r596125` toolchain artifact from Releases; Android 16 kernels use `clang-r563880c`. Then run:

```bash
make O=out gki_defconfig vendor/pineapple_GKI.config vendor/oplus/pineapple_GKI.config
# Optional ThinLTO:
./scripts/config --file out/.config -e LTO_CLANG -d LTO_CLANG_NONE -d LTO_CLANG_FULL -e LTO_CLANG_THIN
make O=out olddefconfig
# Optional MLGO:
export KCFLAGS="-mllvm -regalloc-enable-advisor=release"
make -j"$(nproc)" O=out Image
```

For the complete source-fetching, patching, KernelSU/SUSFS integration and packaging steps, see [`.github/workflows/build-android16.yml`](.github/workflows/build-android16.yml) (Android 16) and [`.github/workflows/build-android17.yml`](.github/workflows/build-android17.yml) (Android 17); both share the build logic in [`.github/workflows/_build-kernel.yml`](.github/workflows/_build-kernel.yml).

## Credits

- [AnyKernel3](https://github.com/AkiHaza/AnyKernel3)
- [KernelSU](https://github.com/tiann/KernelSU)
- [KernelSU-Next](https://github.com/KernelSU-Next/KernelSU-Next)
- [BakaSU](https://github.com/Baka-SU/BakaSU)
- [SUSFS4KSU](https://gitlab.com/simonpunk/susfs4ksu)
- [WildKernels/kernel_patches](https://github.com/WildKernels/kernel_patches)
- [NoMount](https://github.com/maxsteeel/nomount)
- Maintainers of the various ROMs, kernel sources and patch projects
