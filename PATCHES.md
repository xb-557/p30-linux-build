# Patch series

Generated from the verified P30 kernel tree; the apply order is listed in `patches/series`. Baseline and final commit IDs are in `base.rev`.

| Patch | Subject |
|---|---|
| `0001-Add-P30-board-drivers-panel-p5y6-sprd_vsp-IP20-and-T.patch` | Add P30 board drivers: panel-p5y6, sprd_vsp IP20, and |
| `0002-p30-0001-arch-early-boot-and-watchdog.patch` | p30: 0001-arch-early-boot-and-watchdog |
| `0003-p30-0002-clk-sprd-gpu-composite-parent.patch` | p30: 0002-clk-sprd-gpu-composite-parent |
| `0004-p30-0003-gpu-panfrost-and-cpufreq-shared-rail.patch` | p30: 0003-gpu-panfrost-and-cpufreq-shared-rail |
| `0005-p30-0004-drm-sprd-dpu-dsi-and-panel-p5y6.patch` | p30: 0004-drm-sprd-dpu-dsi-and-panel-p5y6 |
| `0006-p30-0005-pmic-regulator-power-usb.patch` | p30: 0005-pmic-regulator-power-usb |
| `0007-p30-0006-rproc-sipc-pmsys-wcn-gnss-shub.patch` | p30: 0006-rproc-sipc-pmsys-wcn-gnss-shub |
| `0008-p30-0007-wifi-sc23xx-fixes-and-ap.patch` | p30: 0007-wifi-sc23xx-fixes-and-ap |
| `0009-p30-0008-bt-sprd-sipc-p30.patch` | p30: 0008-bt-sprd-sipc-p30 |
| `0010-p30-0009-audio-ums9230-jack-detect.patch` | p30: 0009-audio-ums9230-jack-detect |
| `0011-p30-0010-vsp-iommu-dma-heap-uncached.patch` | p30: 0010-vsp-iommu-dma-heap-uncached |
| `0012-p30-0011-media-sprd-camsys-isp-sensors.patch` | p30: 0011-media-sprd-camsys-isp-sensors |
| `0013-p30-0012-trusty-kbuild-hooks.patch` | p30: 0012-trusty-kbuild-hooks |
| `0014-arm64-dts-sprd-add-upstream-style-Teclast-P30-board-.patch` | arm64: dts: sprd: add upstream-style Teclast P30 board |
| `0015-arm64-setup-include-generated-p30_board_dtb.h-from-d.patch` | arm64: setup: include generated p30_board_dtb.h from |
| `0016-misc-vsp-drm-sprd-reset-VSP-on-abnormal-release-and-.patch` | misc/vsp & drm/sprd: reset VSP on abnormal release and |
| `0017-drm-panfrost-rollback-shared-CPU1-voltage-floor-when.patch` | drm/panfrost: rollback shared CPU1 voltage floor when |
| `0018-wifi-sc23xx-fix-multicast-locking-global-fw-wakeup-I.patch` | wifi: sc23xx: fix multicast locking, global fw wakeup, |
| `0019-trusty-hold-cpu_latency_qos-during-std_call32-to-pre.patch` | trusty: hold cpu_latency_qos during std_call32 to |
| `0020-clk-sprd-ums9230-keep-gpll-gate-enabled-for-glitch-f.patch` | clk: sprd: ums9230: keep gpll-gate enabled for |
| `0021-wifi-sc23xx-fix-scan_lock-double-unlock-leak-and-log.patch` | wifi: sc23xx: fix scan_lock double-unlock/leak and log |
| `0022-arm64-dts-sprd-p30-enable-eMMC-HS200-HS400-and-GPU-8.patch` | arm64: dts: sprd: p30: enable eMMC HS200/HS400 and GPU |
| `0023-Revert-arm64-dts-sprd-p30-enable-eMMC-HS200-HS400-an.patch` | Revert "arm64: dts: sprd: p30: enable eMMC HS200/HS400 |
| `0024-wifi-sc23xx-serialize-firmware-wake-route-control-fr.patch` | wifi: sc23xx: serialize firmware wake, route control |
| `0025-arm64-dts-sprd-p30-try-DDR52-and-restore-GPU-850-MHz.patch` | arm64: dts: sprd: p30: try DDR52 and restore GPU 850 |
| `0026-wifi-sc23xx-arm-the-BA-timer-on-gaps-and-advance-pas.patch` | wifi: sc23xx: arm the BA timer on gaps and advance past |
| `0027-power-supply-sc27xx-report-P30-charger-CV-from-the-s.patch` | power: supply: sc27xx: report P30 charger CV from the |
| `0028-power-supply-sc27xx-query-P30-BQ25601-CV-directly.patch` | power: supply: sc27xx: query P30 BQ25601 CV directly |
| `0029-wifi-sc23xx-serialize-scan-ownership-and-defer-stati.patch` | wifi: sc23xx: serialize scan ownership and defer |
| `0030-arm64-dts-sprd-p30-enable-HS200-without-HS400.patch` | arm64: dts: sprd: p30: enable HS200 without HS400 |
| `0031-wifi-sc23xx-drain-P30-scan-events-instead-of-unsuppo.patch` | wifi: sc23xx: drain P30 scan events instead of |
| `0032-arm64-dts-sprd-p30-return-to-DDR52-after-HS200-ADMA-.patch` | arm64: dts: sprd: p30: return to DDR52 after HS200 ADMA |
| `0033-mfd-sprd-sc27xx-pause-P30-PMIC-watchdog-during-syste.patch` | mfd: sprd-sc27xx: pause P30 PMIC watchdog during system |
| `0034-power-supply-bq256xx-poll-P30-charger-state-without-.patch` | power: supply: bq256xx: poll P30 charger state without |
| `0035-usb-musb-sprd_dma-reset-DMA-channel-on-abort-for-pos.patch` | usb: musb: sprd_dma: reset DMA channel on abort for |
| `0036-drm-sprd-suspend-and-resume-display-pipeline-during-.patch` | drm/sprd: suspend and resume display pipeline during |
| `0037-mmc-sdhci-sprd-capture-PHY-and-queue-state-in-host-e.patch` | mmc: sdhci-sprd: capture PHY and queue state in host |
| `0038-wifi-sc23xx-validate-event-lengths-and-diagnose-AP-e.patch` | wifi: sc23xx: validate event lengths and diagnose AP |
| `0039-wifi-sc23xx-initialize-OPEN-flags-and-support-P30-AP.patch` | wifi: sc23xx: initialize OPEN flags and support P30 AP |
| `0040-arm64-p30-use-XZ-for-built-in-initramfs-to-fit-stock.patch` | arm64: p30: use XZ for built-in initramfs to fit stock |
| `0041-wifi-sc23xx-decode-RX-context-from-high-nibble-and-h.patch` | wifi: sc23xx: decode RX context from high nibble and |
| `0042-mmc-sdhci-sprd-preserve-PHY-DLL-across-runtime-resum.patch` | mmc: sdhci-sprd: preserve PHY DLL across runtime |
| `0043-cpuidle-psci-query-Unisoc-TrustOS-SMC-0xbc00000c-bef.patch` | cpuidle: psci: query Unisoc TrustOS SMC 0xbc00000c |
| `0044-usb-musb-sprd-support-role-switch-default-mode-and-o.patch` | usb: musb: sprd: support role-switch-default-mode and |
| `0045-Bluetooth-btsprdsipc-add-bdaddr-override-param-wifi-.patch` | Bluetooth: btsprdsipc: add bdaddr override param; wifi: |
| `0046-arm64-dts-sprd-p30-enable-HS200-OTG-role-switch-BT-f.patch` | arm64: dts: sprd: p30: enable HS200, OTG role-switch, |
| `0047-arm64-dts-sprd-p30-return-eMMC-to-safe-DDR52-after-H.patch` | arm64: dts: sprd: p30: return eMMC to safe DDR52 after |
| `0048-mmc-sdhci-sprd-use-barriered-MMIO-writew-to-flush-AD.patch` | mmc: sdhci-sprd: use barriered MMIO writew to flush |
| `0049-arm64-dts-sprd-p30-enable-HS200-with-barriered-sdhci.patch` | arm64: dts: sprd: p30: enable HS200 with barriered |
| `0050-power-supply-bq256xx-sc27xx-expose-standard-charge_b.patch` | power: supply: bq256xx & sc27xx: expose standard |
| `0051-wifi-unisoc-use-GFP_KERNEL-and-check-NULL-in-sc23xx_.patch` | wifi: unisoc: use GFP_KERNEL and check NULL in |
| `0052-arm64-configs-p30-enable-CONFIG_SECURITY_LANDLOCK-an.patch` | arm64: configs: p30: enable CONFIG_SECURITY_LANDLOCK |
| `0053-arm64-configs-p30-omit-e1000e-to-fit-boot-image-with.patch` | arm64: configs: p30: omit e1000e to fit boot image with |
| `0054-drm-panel-p5y6-follow-panel-enable-and-disable-with-.patch` | drm/panel: p5y6: follow panel enable and disable with |
| `0055-drm-panfrost-drm-sprd-enable-timeline-syncobj-and-pl.patch` | drm/panfrost & drm/sprd: enable timeline syncobj and |
| `0056-drm-sprd-keep-DPU-stopped-across-DPMS-re-enable-unti.patch` | drm/sprd: keep DPU stopped across DPMS re-enable until |
| `0057-media-i2c-ov02a10-fix-HBLANK-add-selection-API-fwnod.patch` | media: i2c: ov02a10: fix HBLANK, add selection API, |
| `0058-arm64-dts-sprd-p30-fix-rear-270-and-front-90-camera-.patch` | arm64: dts: sprd: p30: fix rear (270) and front (90) |
| `0059-arm64-configs-p30-build-CONFIG_FUSE_FS-into-kernel-a.patch` | arm64: configs: p30: build CONFIG_FUSE_FS into kernel |
| `0060-arm64-configs-p30-trim-non-P30-platforms-and-enable-.patch` | arm64: configs: p30: trim non-P30 platforms and enable |
| `0061-trusty-virtio-select-ARCH_HAS_DMA_OPS-for-custom-dma.patch` | trusty: virtio: select ARCH_HAS_DMA_OPS for custom |
| `0062-power-supply-sc27xx-hand-off-P30-battery-SOC-across-dual-boots.patch` | Hand off battery SOC across dual boots |
| `0063-power-supply-sc27xx-use-live-OCV-on-P30-warm-boots.patch` | Use live OCV on P30 warm boots |
| `0064-drm-sprd-drain-the-previous-vblank-wait-before-DPMS-shutdown.patch` | Drain previous vblank wait before DPMS shutdown |
| `0065-wifi-sc23xx-retry-unpublished-SIPC-TX-batches.patch` | Retry unpublished SIPC TX batches and clear stale WLAN queues |
| `0066-media-sprd-recover-ISP-queues-on-rapid-restart.patch` | Restore ISP registers after reset and unblock single-queue streamoff |
| `0067-wifi-sc23xx-close-before-wiphy-lock.patch` | Close live interfaces before the wiphy lock |
| `0068-rpmsg-sprd-keep-sblock-credit-on-full-ring.patch` | Preserve SBLOCK credits on ring saturation |
| `0069-wifi-sc23xx-retry-unpublished-rx-and-tx.patch` | Retry unpublished RX and TX lists without holding up interface close |
| `0070-wifi-sc23xx-p30-sleep-guard-and-aggregation-switch.patch` | P30 firmware sleep guard and optional TX aggregation control |
| `0071-wifi-sc23xx-reconcile-failed-close-before-open.patch` | Retain DMA mappings on unconfirmed CLOSE and retry before OPEN |
| `0072-wifi-sc23xx-prepare-linear-tx-frames.patch` | Linearize TX frames and clear unused checksum offsets |
| `0073-wifi-sc23xx-p30-2g-control-fallback.patch` | P30 2.4 GHz station: route subsequent ARP and UDP DNS over data for five seconds after CMD_TX_DATA status -6 |
| `0074-wifi-sc23xx-bound-command-timeouts-on-p30.patch` | Bound command waits, discard unsent backlog on timeout and wake after lost sleep ACK |
| `0075-soc-sprd-bound-agdsp-wakeups.patch` | Bound audio DSP mailbox waits and retry wakeups without repeating commands. |
| `0076-wifi-sc23xx-defer-p30-station-tx-ba.patch` | Wait for ten data frames on the selected P30 station peer before TX BA setup and space retries by three seconds. |
| `0077-rpmsg-sprd-query-p30-ddr-dfs.patch` | Read DDR frequency and DFS flags through P30 PMSYS channel 22 on demand. |
| `0078-rpmsg-sprd-trial-p30-ddr-dfs.patch` | Run a bounded, opt-in firmware DDR scaling trial and check restoration. |
| `0079-rpmsg-sprd-restore-p30-ddr-dfs.patch` | Validate CM4 frequency entries and request the initial DDR floor before disabling DFS. |
| `0080-rpmsg-sprd-p30-ddr-table.patch` | Match the seven P5Y6 DDR rates and the trailing zero returned by firmware. |
| `0081-rpmsg-sprd-p30-ddr-policy.patch` | Replace the trial with opt-in awake and suspend floors and verified shutdown. |
