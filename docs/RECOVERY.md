# GL-MT3600BE (Beryl 7) — vendor U-Boot recovery

## Evidence

This procedure is documented by GL.iNet for the exact model GL-MT3600BE.
Source: https://docs.gl-inet.com/router/en/4/faq/debrick/
The vendor page is dated 2026-06-12 (checked 2026-11-30).

## Vendor-documented recovery sequence

1. Prepare a computer with Ethernet and download the **U-Boot-compatible**
   firmware for GL-MT3600BE from the official device download center:
   https://dl.gl-inet.com/router/mt3600be
2. Power the router off. Connect the computer to the router's Ethernet LAN
   port. Leave all other router ports disconnected.
3. Hold Reset while powering the router on.
4. For GL-MT3600BE, the blue LED flashes seven times and then becomes solid
   white. Release Reset when the pattern changes.
5. Set the computer's Ethernet IPv4 address to 192.168.1.2 with subnet mask
   255.255.255.0.
6. Open http://192.168.1.1. This is the U-Boot Web UI.
7. Select the downloaded U-Boot-compatible firmware file and start the
   firmware update.
8. Wait approximately three minutes. Do not remove power during the update.
9. When the router indicates completion, restore the computer's normal
   network settings and reconnect.

The vendor warns that U-Boot recovery removes router settings and installed
plugins. The Web UI can vary between production batches/U-Boot versions.

## Important boundaries

- This documents the **vendor recovery path**, not a custom recovery build.
- The download center exposes separate "Common Upgrade" and "Uboot" downloads.
  Choose the U-Boot-compatible download for this procedure. Do not assume a
  Common Upgrade/sysupgrade image is accepted by the bootloader.
- The exact binary filename, container format, internal image layout and
  validation/signature rules must be recorded from the downloaded official
  package and its SHA256 metadata before we write any custom image guidance.
- Do not use firmware for another model or a MediaTek reference board.
- Do not interrupt power during a recovery update.
- Recovery is not a substitute for preserving Factory/NVMEM calibration and
  identity data before experimental development.

## Remaining research

1. Resolve the official download-center U-Boot link for the current Beryl 7
   stable release and record filename, size, SHA256 and version.
2. Inspect the package offline (headers, container structure, embedded
   components) without modifying the router.
3. Compare the package's embedded components with the Linux DTS partition
   declarations, while keeping NMBM logical/physical mapping distinctions.
4. Determine whether the recovery Web UI assets or source are publicly
   available. Do not claim localization is implemented until the exact page
   and build path are identified.
5. Keep all flash writes outside this research task. No BL2/FIP/U-Boot/env
   modification is authorized by this document.

## Source

GL.iNet, "Using Uboot to unbrick your router":
https://docs.gl-inet.com/router/en/4/faq/debrick/
Relevant exact-model details: GL-MT3600BE LED pattern (7 blue flashes then
solid white), static client address 192.168.1.2/24, Web UI at 192.168.1.1,
and warning that settings/plugins are removed.


## Critical distinction: firmware recovery vs. bootloader replacement

GL.iNet publishes a separate procedure titled "Upgrade Uboot version":
https://docs.gl-inet.com/router/en/4/faq/upgrade_uboot_version/

That procedure uses the distinct URL `http://192.168.1.1/uboot.html` and an actual
U-Boot binary supplied by GL.iNet support. The vendor explicitly warns that
this operation is very dangerous: a failed update can permanently brick the
device with no normal recovery path, and it is generally not recommended.

This is **not** the normal debrick procedure described above.

For this project:
- Normal recovery uses the root page `http://192.168.1.1/` and a model-specific
  U-Boot-compatible **firmware image**.
- `/uboot.html` is the separate bootloader-update interface. Do not open it
  for routine recovery and do not upload firmware images there.
- Never treat a download labelled "Uboot" in the download center as a
  bootloader binary solely because of its label; confirm the vendor's exact
  package type and intended UI.
- Do not attempt U-Boot replacement without an exact GL-MT3600BE-specific
  image, verified provenance/hash, and a documented independent recovery
  route. This project does not currently authorize such an update.

The normal debrick page explicitly lists GL-MT3600BE: blue LED flashes seven
times, then becomes solid white. It instructs the user to visit the root
`http://192.168.1.1/`, upload the U-Boot-compatible firmware, and wait about
three minutes. It also warns that settings and installed plugins are removed.

Sources:
- Normal recovery: https://docs.gl-inet.com/router/en/4/faq/debrick/
- Dangerous bootloader upgrade: https://docs.gl-inet.com/router/en/4/faq/upgrade_uboot_version/
