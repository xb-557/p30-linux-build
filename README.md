# Teclast P30 Mainline Linux — kernel port

Mainline Linux kernel port for the **Teclast P30 (P5Y6 / Unisoc UMS9230 / T606)** tablet, based on the `ums9230-mainline` Linux `7.1.0-rc1` tree.

This repository is the standalone, reviewable form of the kernel changes (78 patches). The assembled full source tree is published separately as the `p30-linux-full` repository, which is directly buildable; this repository remains the patch-series form for review and rebasing onto newer `ums9230-mainline` branches.

Patch 71 retains DMA buffers after an unconfirmed interface close and retries the close before reopening. It does not address all radio packet loss.

Patches 67–70 close network interfaces before unregistering the radio,
preserve SBLOCK pool credits, retry unpublished RX/TX descriptors and defer
P30 firmware sleep while TX buffers are outstanding. The root-only
`sc23xx_wlan` parameters `p30_tx_guard` (default on) and `p30_no_agg`
(default off) allow independent testing. The latter requests unaggregated
station TX frames only. It does not disable RX aggregation or change Bluetooth
pairing. Keep a working boot backup. Wi-Fi and Bluetooth coexistence still
requires sustained hardware testing.

**Wi-Fi testing** — Build `8bf16518f` showed intermittent gateway and HTTPS failures on both bands without a TX timeout. Patch 65 covers unpublished batches only. Keep a known-good boot backup.

## Contents

- `patches/0001..0078-*.patch` + `patches/series` — the complete 78-commit patch series
- `arch/arm64/boot/dts/sprd/ums9230-teclast-p30.dts` — final board device tree
- `arch/arm64/configs/p30.config` — P30 config fragment (Debian / Arch Linux ARM / Fedora rootfs compatible)
- `initramfs/init` — built-in initramfs script (auto-detects F2FS / ext4 / Btrfs)
- `base.rev` — baseline commit and final commit of the series
- `PATCHES.md` — patch list with subjects
- `COPYING`, `LICENSES/` — Linux kernel license terms

`base.rev` records the port's reference baseline (`ums9230-mainline` Linux `7.1.0-rc1`) and the final tree after the 78 patches. The original build repository used a squashed baseline commit; for publishing as a kernel fork, apply the series onto the real upstream/community base with its full history:

```bash
git clone --branch ums9230 https://codeberg.org/ums9230-mainline/linux linux-p30
cd linux-p30
git checkout -b p30/v7.1 "$BASE_COMMIT"  # set to the matching upstream baseline first

# Apply the series
while read -r p; do git am "../p30-linux-build/patches/$p" || exit 1; done < "../p30-linux-build/patches/series"
```

The exported patches in `patches/` were generated from the verified build tree; if your base has small differences, use `git am -3` or rebase the individual patches.

## Building

Requirements: an aarch64 cross toolchain (`gcc-aarch64-linux-gnu` or LLVM/clang) and `dtc`, `libfdt`, `bc`, `flex`, `bison`, `openssl` development packages on the build host.

```bash
export ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu-

# Seed a base config then merge the P30 fragment
mkdir -p ../build-p30
mkdir -p ../build-p30
make O=../build-p30 defconfig
scripts/kconfig/merge_config.sh -m -O ../build-p30 ../build-p30/.config arch/arm64/configs/p30.config
make O=../build-p30 olddefconfig

# Device tree
make O=../build-p30 sprd/ums9230-teclast-p30.dtb

# Kernel image (built-in initramfs configuration is handled by the build helper)
# Generate the board handoff header with the p30-mainline build helper first.
test -s arch/arm64/kernel/p30_board_dtb.h || exit 1
make O=../build-p30 -j"$(nproc)" Image
```

The board-support repository (`p30-mainline`) contains `scripts/build_kernel.py`, which automates config merge, DTB generation, the board-DTB handoff header (`arch/arm64/kernel/p30_board_dtb.h`, generated at build time and not committed), optional QEMU self-test and boot-image packing with a **user-supplied** stock boot template.

The final `p30.dtb` and `Image` are written under `arch/arm64/boot/` in the build directory (`dts/sprd/ums9230-teclast-p30.dtb`, `Image`).

## Hardware support

| Subsystem         | Status          | Notes                                                                                                                   |
| ----------------- | --------------- | ----------------------------------------------------------------------------------------------------------------------- |
| CPU / SMP         | Working         | 8 cores online; cpufreq/shared-rail policy still being refined                                                          |
| GPU               | Working         | Mali-G57 MC1 via Panfrost, devfreq + thermal; PanVK is experimental                                                     |
| Display           | Working         | MIPI DSI panel P5Y6 (800x1280@60), DPU, PWM backlight + DPMS sleep                                                      |
| Touch             | Working         | Silead touchscreen, multi-touch, rotation mapping                                                                       |
| Storage           | Working         | eMMC HS200 with barriered SDHCI-SPRD ADMA2; F2FS/ext4/Btrfs root                                                        |
| Wi-Fi             | Working         | SC23xx over SPRD SIPC; 5 GHz STA + AP/hotspot; power-save disabled by default                                           |
| Bluetooth         | Working         | `btsprdsipc` over SIPC; A2DP source, HID keyboard/mouse                                                                 |
| Audio             | Working         | UMS9230 sound card, ALSA UCM2, PipeWire/WirePlumber, jack detect                                                        |
| Cameras           | Working (basic) | OV5675 rear / OV02A10 front via libcamera simple pipeline + WirePlumber; image quality and photo saving still need work |
| Video decode      | Working         | VSP IP20 + IOMMU + `system-uncached` DMA heap; user-space VA-API driver in `p30-libva-sprd-vsp`                         |
| USB               | Working         | MUSB role switch, OTG, USB ACM serial console                                                                           |
| Charger / battery | Working         | sc27xx fuel gauge + BQ25601 charger, bypass/conservation charge control                                                 |
| Suspend           | Working         | s2idle with PMIC watchdog pause + USB recovery; CPU7 idle workaround for >300 s suspend                                 |
| RTC / sensors     | Partial         | RTC works; sensors over PMSYS/SIPC still being brought up                                                               |

Known issues and pending work: long-term DPMS stability after patch 0064, camera tuning, PanVK stability, CPU7 deep-idle workaround, and hardware-specific calibration data that must stay on-device.

## P30 DDR diagnostics (patch 77)

On the PMSYS SIPC device, root can read `p30_ddr_freq`, `p30_ddr_enabled` and `p30_ddr_auto`. The first read acknowledges the firmware OPEN. Each read requests one value without changing the frequency policy. A missing OPEN returns ENOTCONN. After a 500 ms timeout the endpoint rejects further reads until reinitialization because responses have no sequence number. These awake samples cannot establish DDR self-refresh during suspend. On P5Y6 the firmware reported frequency 1600 with both DFS flags at 0 across 24 display-on samples, five under memory load and seven with the display off. The CRTC was inactive and the GPU runtime-suspended during the display-off check. The tablet was charging over USB and had not entered system suspend.

**P5Y6 test warning.** Leave `p30_ddr_trial` unused. In the first hardware trial, all ten samples reported 256 with both flags enabled. Disabling both flags left the frequency at 256. The restoration check returned EIO and a normal Linux reboot restored 1600 with both flags off. Do not wire this trial into a boot or suspend hook. Load scaling and energy savings remain unverified.

Patch 78 adds an opt-in, root-only `p30_ddr_trial` on the same device. Writing `test` requires both flags off. It requests firmware DFS and automatic mode, samples ten times at one-second intervals, then requests both modes off and checks the initial frequency and flags. It never sets a target rate. Keep the system awake, save work and prepare a reboot path before testing. A firmware hang may prevent cleanup. Reboot if restoration cannot be verified. No trial runs at boot.

## What is in the 78 patches

The series includes board bring-up, driver fixes and upstreamable changes across:

- **Storage**: `mmc/sdhci-sprd` barriered MMIO writes to flush ADMA2 descriptors, r11 tuning period fix, PHY DLL restore across runtime-resume, Auto-CMD23 locking, HS200/DDR52 device-tree adjustments.
- **Display**: panel P5Y6 driver, `drm/sprd` DPU/DSI bring-up, suspend/resume, DPMS re-enable fix, PWM backlight handling.
- **Camera / media**: `sprd` camsys/ISP, OV5675 and OV02A10 sensor support, OV02A10 HBLANK/selection/flip fixes, camera orientation DT.
- **Wi-Fi / Bluetooth**: SC23xx SIPC fixes (locking, scans, BA timer, AP mode, RX context, event validation, firmware wake), `btsprdsipc` BD address override, PMSYS/WCN remoteproc and SIPC.
- **Graphics**: Panfrost shared CPU1 voltage floor rollback, devfreq/thermal integration, timeline syncobj + plane prepare_fb, PanVK preparation.
- **Audio**: UMS9230 sound card, jack detection, microphone routing.
- **Power / USB / Trusty**: BQ25601 + sc27xx charger/fuel-gauge fixes and standard `charge_behaviour`, PMIC watchdog pause across suspend, PSCI CPU idle Trusty SMC query, Trusty virtio fixes, MUSB role-switch and DMA abort reset.
- **Device tree / config**: Teclast P30 upstream-style DTS, `p30.config` fragments and initramfs integration.

## Booting and flashing

Keep the Android A slot intact. The P30 uses the bootloader's `boot_b` partition for Linux; only `boot_b` should be flashed, never `boot_a`, `vbmeta*`, `super` or bootloader/firmware partitions. See `../p30-mainline/docs/flashing.md` for the full procedure and rescue path.

## License

The Linux kernel and these changes are provided under **GPL-2.0 WITH Linux-syscall-note**; see `COPYING` and `LICENSES/`. Individual source files follow their upstream SPDX license notices.

## Related repositories

- `p30-mainline` — device support, recipes, build/flash scripts, docs
- `p30-libva-sprd-vsp` — standalone MIT VA-API driver for VSP IP20

Patches 65 and 66 address SC23xx TX queue recovery and ISP stream
restart. Keep the CPU7 deep idle guard and HS200 settings enabled.
