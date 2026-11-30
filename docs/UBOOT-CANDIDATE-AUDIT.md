# U-Boot candidate audit: yzhupro-eng/mt3600be-uboot

Date: 2026-11-30
Target: GL.iNet GL-MT3600BE / MediaTek MT7987A
Status: source review only; no code imported and no device writes.

## Candidate

Repository: https://github.com/yzhupro-eng/mt3600be-uboot
Purpose stated by its README: build-only U-Boot/ATF port for GL-MT3600BE.
Pinned upstream in its workflow/README:
- hanwckf/bl-mt798x
- commit abe158087c80ed1896f2c281e2dae5e43ffbee41

The repository contains:
- board U-Boot DTS and U-Boot glue DTSI;
- U-Boot defconfig;
- ATF BL2 defconfigs for SPI-NAND and UART RAM boot;
- an ATF patch selecting SPIM2 for SPI-NAND;
- a script that applies these changes to the pinned upstream tree;
- a manually triggered GitHub Actions build workflow.

The repository README describes two distinct artifacts:
- FIP image intended by its author for the FIP partition;
- BL2 RAM-boot artifact intended for mtk_uartboot, explicitly not for flashing.

These are author-described intentions, not independent validation of compatibility or safety.

## Technically relevant findings

1. The board DTS and ATF patch target SPI-NAND on SPIM2
   (controller base 0x11009800, GPIO25-30), not the SPIM0 path used by the
   upstream reference configuration. This matches the key hardware distinction
   recorded in the Linux Beryl 7 DTS, but must still be independently confirmed
   against the exact board revision and running device.
2. The normal ATF defconfig selects SPI-NAND, SPIM2 preference and NMBM.
3. The RAM variant selects RAM boot with UART download. It is intended for
   non-flash test loading; do not treat it as a normal firmware image.
4. U-Boot defconfig enables NMBM, MTK web failsafe, BL2/FIP verification,
   environment in the u-boot-env MTD partition, and a hard-coded MTD partition
   string. These settings require line-by-line comparison with the exact
   factory firmware and device-side MTD/NMBM output before any use.
5. The candidate U-Boot partition string specifies:
   `nmbm0:1024k(bl2),512k(u-boot-env),4096k(factory),2048k(fip),256k(log),256k(cfg),483840k(ubi)`.
   This must not be copied into our build without resolving its exact capacity
   and NMBM-reserved-space assumptions against the Beryl 7 DTS and live MTD
   geometry.
6. The candidate README says its FIP output is intended for FIP at offset
   0x580000, size 2 MiB. The Linux DTS independently declares an FIP partition
   at that offset and size. Matching offset/size alone does not establish
   compatibility: FIP packaging, BL2 expectations, secure verification,
   rollback/version policy and board-specific DRAM/flash init remain to verify.
7. The helper script modifies the upstream ATF/U-Boot source tree and build.sh.
   It is a build preparation script, not a recovery script. It does not by
   itself establish a safe update or rollback path.
8. Repository metadata at audit time: public, created 2026-10-01, latest
   source commit 2026-10-01, no declared license, no releases and no published
   binary downloads. Treat it as a technical reference, not a maintained vendor
   support channel. Review licensing of the upstream and patch payload before
   redistributing any derived source or binaries.
9. The GitHub Actions workflow is `workflow_dispatch` only (manual trigger),
   builds against the pinned upstream commit by default, and has a separate
   `apply_only` mode. Its patch checks are textual grep checks, not runtime
   hardware tests. The artifact-upload step uses `if: always()`, so the mere
   presence of an Actions artifact must not be interpreted as a successful
   build; inspect the job conclusion and build logs. The workflow does not
   provide a device-side compatibility test, recovery validation, signed-image
   verification report, or a verified rollback path.
10. The U-Boot defconfig enables `CONFIG_MTK_UPGRADE_BL2_VERIFY` and
    `CONFIG_MTK_UPGRADE_FIP_VERIFY`, while `CONFIG_MTK_UPGRADE_IMAGE_VERIFY`
    is disabled. This is not enough to conclude what is cryptographically
    verified: inspect the pinned upstream implementation and actual BL2/FIP
    packaging before drawing conclusions about signature enforcement.

## Decision

Keep this repository as a high-priority research candidate. Do not cherry-pick,
build for flashing, upload artifacts to the router, or write FIP/BL2 at this
stage.

The safest next experiment, if the prerequisites are met, is to build the
candidate in an isolated CI job and inspect artifacts offline. The RAM-boot
path may be studied separately, but only after verifying the exact UART
electrical interface and the mtk_uartboot protocol for this board. No live
RAM boot is authorized yet.

## Required verification before any device test

- Obtain the exact official GL-MT3600BE firmware/recovery package and record
  SHA256, version, container structure and component versions.
- Read-only capture from the actual router: /proc/mtd, /proc/cmdline,
  NMBM/MTD initialization logs, and MTD sizes/erase sizes.
- Compare candidate U-Boot DTS, ATF BL2 configuration, U-Boot defconfig,
  partition map, NMBM reserve policy, environment layout and verification
  configuration with factory artifacts and the Linux DTS.
- Determine whether the device's boot chain verifies/signs BL2/FIP and whether
  the candidate can preserve all factory calibration/identity data.
- Establish an independent recovery path before any write operation.

## Sources reviewed

- Candidate repo: https://github.com/yzhupro-eng/mt3600be-uboot
- Candidate patch script:
  https://github.com/yzhupro-eng/mt3600be-uboot/blob/main/m2/apply-mt3600be.sh
- Candidate U-Boot defconfig:
  https://github.com/yzhupro-eng/mt3600be-uboot/blob/main/m2/uboot-configs-mt7987_glinet_gl-mt3600be_defconfig
- Candidate ATF configs:
  https://github.com/yzhupro-eng/mt3600be-uboot/tree/main/m2
- GL.iNet normal recovery:
  https://docs.gl-inet.com/router/en/4/faq/debrick/
- GL.iNet warning on bootloader replacement:
  https://docs.gl-inet.com/router/en/4/faq/upgrade_uboot_version/
