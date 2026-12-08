# BluedMC kernel for amethyst

GKI kernel for the **Redmi Note 14 Pro+ 5G (`amethyst`)**, SM7635 "volcano" (Snapdragon 7s Gen 3).
Since v1.4 it's built on Google's **android14-6.1-2026-09_r10** (Linux **6.1.176**) with [TechAmethyst](https://github.com/TheTechGuy69/techamethyst-kernel)'s changes, the HyperOS display-flicker fix, the [WildKernels](https://github.com/WildKernels/GKI_KernelSU_SUSFS) feature set and SM7635 compiler tuning. (v1.1–v1.3: TechAmethyst v1.2, Linux 6.1.138.)
The KMI stays identical, so Xiaomi's prebuilt vendor modules keep loading. Every build is gated against the imports of the stock `.ko` files.

> ⚠️ **Experimental.** A broken kernel means a boot loop. Keep a copy of the boot.img you run now, and an unlocked bootloader.

## Device
| | |
|---|---|
| Phone | Redmi Note 14 Pro+ 5G, `amethyst` |
| SoC | SM7635 "volcano": 4× Cortex-A520 + 3× A720 + 1× prime A720 (all Armv9.2-A), Adreno 810 |
| Stock kernel | `6.1.138-android14-11-g0c3d559bcd85` (HyperOS 3.0 vendor) |
| BluedMC kernel | android14-6.1 GKI, Linux 6.1.176 (android14-6.1-2026-09_r10), KMI generation 11 |

## Features
From TechAmethyst v1.2:
- **KernelSU-Next** (pershoot `dev-susfs`) built in, plus **SUSFS v2.x**. Use the **stock** init_boot, not a KSU-patched one.
- TCP BBR, NTFS3, a wakelock blocker (`/sys/module/wakeup/parameters/ta_ws_block`), MGLRU, zram lzo-rle.

Added by BluedMC (one commit each on the `kernel` branch):
| Commit | What |
|---|---|
| `brand` | `uname -r` ends in `-BluedMC-vX.Y`; status node `/sys/kernel/bluedmc/{version,features}` |
| `misc` | tmpfs xattr + POSIX ACL |
| `net` | IP sets, xt_set / addrtype / recent / LOG, IPv6 NAT + MASQUERADE, REJECT, CAKE, TTL/HL, connmark, BIC/Westwood/HTCP, WireGuard |
| `cifs` | SMB/CIFS client |
| `ntsync` | `/dev/ntsync` (Wine/Proton) |
| `bbg` | [Baseband Guard](https://github.com/vc-teahouse/Baseband-guard) LSM: blocks writes to critical partitions (modem, bootloaders, …) |
| `bbrv3` | TCP BBRv3, now the default congestion control (BBR v1 is still available as `bbr`) |
| `perf` | WildKernels performance patches (memcpy/memcmp/clear_page, f2fs/ext4/dcache tuning, log-spam cuts). The wakelock-timeout and freeze-timeout patches are left out. |
| `opt` | full LTO (CPU tuning: see `clang18`). `-O3` up to v1.4; the kernel default `-O2` since. |
| `lz4` | LZ4 v1.10.0 + arm64 NEON decompressor (zram uses lz4 on HyperOS; port by yuhangle) |
| `clang18` | built with AOSP clang 18 (r522817) and `-mtune=cortex-a720`. KCFI type hashes are identical to the clang 17 build, so vendor modules are unaffected. |
| `ksun` | **KernelSU-Next v3.4.2** (pershoot `dev-susfs` 4776e7c, version 33554) + **SUSFS v2.4.0** (susfs4ksu f76b81f): the same pair as WildKernels r23. Adds SUSFS priority-UID filter. Use KernelSU-Next manager v3.4.2 or newer. |
| `autofdo` | **AutoFDO**: compiled with a sample profile of real kernel use on amethyst (`profiles/bluedmc.afdo`, ~81M samples, ~6.5 h from two phones). See docs/AUTOFDO.md. |

Opt-in variants (separate zips, experimental):
| Stage | What |
|---|---|
| `sukisu` | **SukiSU Nova** (`builtin-new`, built in, SUSFS v2.4.0) instead of KernelSU-Next. `uname -r` ends in `-SukiSU`. Use the SukiSU Nova manager v3.0.0+. No KPM. |
| `lean` | turns off `init_on_alloc`, kernel-stack offset randomisation and KFENCE defaults. Slightly faster, less hardened. |


About `-mtune`: the AOSP clang 17 that the 6.1 manifest pins has no Cortex-A720 model, so TechAmethyst's `-mtune=cortex-a720` was silently dropped. BluedMC v1.1 tuned for the A710 instead. Since v1.2, BluedMC builds with clang 18, which does have the A720 model. This only changes instruction scheduling, not the instruction set.

## Changelog
**v1.6**
- **Less background memory work:** watermark boosting and proactive compaction off by default (kswapd/kcompactd wake less)
- Idle load balancing checks the little cores first; remote wake-ups without an IPI (`TTWU_QUEUE` off, the cores share the DSU L3)
- Fewer small allocations in BPF map syscalls and mbcache; always-on LSE atomics
- No filesystem sync before every suspend (`CONFIG_SUSPEND_SKIP_SYNC`)
- **New AutoFDO profile:** 18 recordings on v1.2–v1.6 (was 8)
- Source: `patches/v1.6-sched-mm-power.patch` (8 commits, Sultan Alsawaf's Pixel kernel and kdrag0n), applied after the v1.5 patch

**v1.5**
- **Scheduler and idle tweaks** from Sultan Alsawaf (via chkndrp's amethyst kernel): tasks no longer get pushed to big cores without need, zero migration cost to use the shared DynamIQ cache, leaner idle loop and wake-up path, PELT utilisation fixes
- **Fewer small allocations** in hot paths (SELinux contexts, kernfs writes, prctl, DRM bridge) and quieter binder logging
- **Booster lock**: HyperOS/vendor boosters (`init` scripts, `NodeLooperThrea`) can no longer change swappiness or turn schedstats on
- **Power-efficient workqueues** by default: background kernel work runs on CPUs that are already awake
- swap page-cluster 0 (better for zram), low-battery boot fix for the cpufreq governor
- **-O2** instead of `-O3` (upstream's default; `-O3` showed no real gain)
- Source: `patches/v1.5-sched-mm-power.patch` (27 commits, applied after the stages)

**v1.4**
- New base: android14-6.1-**2026-09_r10**, Linux **6.1.176** (38 sublevels of upstream fixes), with the HyperOS flicker fix (revert of "drm: Add valid clones check")
- Built with **AOSP clang 20** (r547379); KCFI type hashes unchanged
- **fq_codel** is the default queue from boot (Wi-Fi was left on pfifo_fast)
- SukiSU Nova variant zip alongside the KernelSU-Next one

**v1.3**
- KernelSU-Next v3.4.1 → **v3.4.2** (pershoot dev-susfs 4776e7c, version 33554). Update the manager to v3.4.2 or newer.
- SUSFS v2.3.0 → **v2.4.0** (new: priority-UID filter)
- **AutoFDO** profile-guided build from real amethyst usage
- AutoFDO recorder KernelSU module with WebUI (`tools/afdo/ksu-module`): contribute your own usage data

**v1.2**: LZ4 1.10 + NEON, clang 18 with `-mtune=cortex-a720`. **v1.1**: rebased on 6.1.138 (no flicker on HyperOS).

## Help improve the profile
Install the **BluedMC AutoFDO recorder** module, record a session of normal use from its WebUI, tap *Pack all for PC*, and send the `.tar.gz`. It contains only kernel code addresses and the kernel version, with no app data. Recordings from several people make the profile fit everyone's usage.

## Newer GKI sublevels and the HyperOS flicker
On HyperOS, Xiaomi's prebuilt display driver (`msm_drm` / `mi_disp`) makes the screen **flicker or pulse** on GKI sublevels after 6.1.138, even though every module loads cleanly. BluedMC v1.0 (6.1.172) showed this, as do WildKernels issues #140 (amethyst, 6.1.141) and #283 (Xiaomi 14, 6.1.176), so v1.1–v1.3 stayed on 6.1.138.
The cause is ACK commit [`ffb55ddf2685` "drm: Add valid clones check"](https://android.googlesource.com/kernel/common/+/ffb55ddf26850a8af666d9c04086ad9b34b6a8a4%5E%21/) (6.1.141, from Qualcomm's concurrent-writeback series): it rejects atomic commits whose encoders aren't listed as each other's `possible_clones`, which Xiaomi's driver doesn't set up. Thanks to chkndrp for finding it.
**v1.4 reverts it** (`patches/revert-drm-valid-clones-check.patch`) and moves to 6.1.176; tested on amethyst with no flicker.

## Installing (HyperOS)
Releases ship **one AnyKernel3 zip**: `BluedMC-vX.Y-amethyst-*.zip`, plus `SHA256SUMS` and `config.txt`.
It only replaces the kernel `Image` in your current `boot` partition. Your HyperOS ramdisk, init_boot, vendor_boot, dtbo and system_dlkm are all left as they are.

You need:
- an unlocked bootloader
- HyperOS 3 (stock kernel 6.1.138). The stock system_dlkm and vendor modules pass the KMI gate against BluedMC.
- the **stock init_boot**. KernelSU-Next is built into the kernel; a Magisk/KSU-LKM-patched init_boot conflicts with it.
- a backup of your current boot. With root (single quotes outside, so PowerShell and bash both pass `$(...)` through to the phone):
  ```
  adb shell 'su -c "dd if=/dev/block/by-name/boot$(getprop ro.boot.slot_suffix) of=/sdcard/boot_backup.img"'
  adb pull /sdcard/boot_backup.img
  ```
  The file should be 100,663,296 bytes. Without root, use the `boot.img` from the HyperOS fastboot ROM of the **exact** version you run.

Flash the zip with one of:
- the **KernelSU-Next manager** (or another KSU/Magisk manager): Install → select the zip
- a custom recovery that supports amethyst
- [Kernel Flasher](https://github.com/capntrips/KernelFlasher)

Then reboot.

Developers can also build a fastboot `boot.img` with `BOOT_IMG=1 scripts/build.sh pack`.

**Check after boot**
```
adb shell uname -r                                   # ...-BluedMC-vX.Y
adb shell cat /sys/kernel/bluedmc/features
adb shell "su -c 'dmesg | grep -ciE \"disagrees about version|Unknown symbol|module verification failed\"'"   # 0
adb shell "su -c 'lsmod | wc -l'"                    # about the same as before (≈494)
```
Then check Wi-Fi, mobile data, touch, fingerprint, charging, camera, audio and deep sleep.

**Rollback:** in fastboot (Power + Volume down), run `fastboot flash boot boot_backup.img`, then `fastboot reboot`.

## Building
Local (WSL2/Linux on ext4, ~60 GB free, 16 GB+ RAM; full LTO wants ~24 GB RAM+swap):
```bash
git clone https://github.com/BluedMC-Amethyst/kernel_xiaomi_amethyst bluedmc && cd bluedmc
TOP=~/AmethystGKI/ws138 scripts/build.sh setup          # Kleaf workspace + kernel branch as common/
TOP=~/AmethystGKI/ws138 scripts/build.sh setup_clang18  # AOSP clang 18 (r522817), registered with Kleaf
TOP=~/AmethystGKI/ws138 scripts/build.sh all            # build -> KMI gate -> AnyKernel3 zip in dist/
```
Optional `BOOT_IMG=1` also makes a fastboot boot.img. `BOOT_TEMPLATE=<boot.img of your ROM>` copies that image's patch level and AVB props.
`LTO=thin` builds faster.

GitHub Actions: **Actions → Build BluedMC kernel → Run workflow**. Give it a `release_tag` to publish a pre-release.

### Making a new version
The base is a Google monthly tag plus `patches/base-6.1.176-techamethyst-susfs.patch` (TechAmethyst v1.2's changes minus its old SUSFS, plus susfs4ksu f76b81f) and `patches/revert-drm-valid-clones-check.patch`. The feature commits are produced by `scripts/bluedmc_features.sh`:
```bash
git -C $TOP/common fetch --depth 1 https://android.googlesource.com/kernel/common refs/tags/android14-6.1-2026-09_r10
git -C $TOP/common checkout -B kernel FETCH_HEAD
git -C $TOP/common am $PWD/patches/base-6.1.176-techamethyst-susfs.patch $PWD/patches/revert-drm-valid-clones-check.patch
BMC_VER=v1.4 scripts/bluedmc_features.sh all     # brand misc net cifs ntsync bbg bbrv3 perf opt lz4 clang18 clang20 ksun fqcodel autofdo
git -C $TOP/common am $PWD/patches/v1.5-sched-mm-power.patch $PWD/patches/v1.6-sched-mm-power.patch && BMC_VER=v1.6 scripts/bluedmc_features.sh version   # v1.5/v1.6
scripts/bluedmc_features.sh sukisu                # optional: SukiSU variant on a separate branch
```
Needs `scripts/build.sh setup_clang18 setup_clang20` first. Build and gate after each stage when changing things.

### KMI gate
`tools/kmi_gate.sh` (from TechAmethyst) checks every symbol that every stock module imports against the new `Module.symvers`.
`gate/stock-hyperos3/` holds the import list of the HyperOS 3.0 amethyst modules: vendor_boot 344, vendor_dlkm 311, system_dlkm 60, 38,942 imports.
It has only symbol names, CRCs and module names, with no vendor code, so CI can gate without the stock images. To regenerate it:
```
tools/kmi_gate.sh --save gate/stock-hyperos3 vendor_boot=<dir> vendor_dlkm=<dir> system_dlkm=<dir>
```

## Repository layout
| Branch | Content |
|---|---|
| `main` | scripts, tools, CI, gate data, changelogs |
| `kernel` | full kernel source: TechAmethyst history + one BluedMC commit per feature |

## Credits
TechAmethyst by TheTechGuy69 · WildKernels (GKI_KernelSU_SUSFS, kernel_patches) · KernelSU-Next (rifsxd) and the pershoot fork · susfs4ksu (simonpunk) · Baseband-guard (vc-teahouse) · AnyKernel3 (osm0sis; arm64 tools from WildKernels/AnyKernel3) · Google's Android Common Kernel and Kleaf.

## License
GPL-2.0. The kernel source of every release is on the `kernel` branch, tagged with the release version.

No warranty. You flash at your own risk.
