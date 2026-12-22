# Cicada-WiSUN-HW
IoT Communications Module for Energy Access. A quick way to get production ready, bi-directional communications for your IoT embedded device.

This repository contains the hardware design (KiCad sources, schematic PDF) and manufacturing files (BOM, Gerbers, drill, pick-and-place, stackup) for the Cicada Wi-SUN module, version V2.2.0. The module is based on the Texas Instruments CC1352P7 (U2).

## Firmware

The CC1352P7 runs the Wi-SUN IoT modem firmware originally developed by Okra Solar. It exposes an AT command interface to the host device.

- **Source:** [okrasolar/wisun_iot_modem](https://github.com/okrasolar/wisun_iot_modem)
- **Toolchain:** the firmware has to be compiled against the TI SimpleLink CC13xx/CC26xx SDK. The latest SDK version known to work is **7.41.00.17**.
- **Bootloader:** the application expects **MCUBoot**, which also has to be compiled and flashed from the SimpleLink SDK.

> Okra Solar has reportedly made further changes to the firmware and ported it to the CC1354P10. These changes are not yet published in the repository above.

### Flashing

1. Programmer: a **TI LP-CC1352P7-1 LaunchPad** (on-board XDS110 debug probe), used with **TI UniFlash**.
2. Connect the LaunchPad's debug output to the module's programming header (**J4**, 2×7 1.27 mm; please check the pinout against the schematic in `design/pdfs/`).
3. Flash the MCUBoot bootloader built from the SimpleLink SDK.
4. Flash the Wi-SUN modem application image at address **0x00**.

### End-of-line testing (optional)

Okra Solar ran transmit and receive signal-strength tests after flashing, based on the `rfDiagnostics` examples in the SimpleLink SDK. Whether you need these depends on your manufacturing process.

### Licensing note

The firmware builds on several parts of the TI SimpleLink SDK, which come under different licences. For this reason, the firmware repository does not carry a single licence file. Compiled binaries based on the publicly released source may be shared, but check TI's licence terms before redistributing them. This repository therefore links to the source and build instructions instead of shipping a binary image.

## Repository structure

- `design/source/kicad/`: KiCad project (schematic and PCB)
- `design/pdfs/`: schematic as PDF
- `design/doc/`: datasheets and reference notes (incl. the LP-CC1352P7-1 LaunchPad schematic)
- `P-1000101_Cicada WiSun-manufacturing/`: BOM, Gerbers, drill files, pick-and-place, stackup and ECN

## Community

Questions and contributions are welcome on the [OSEA community Discord](https://discord.osea-community.org). See [CONTRIBUTING.md](CONTRIBUTING.md) and the [Code of Conduct](CODE_OF_CONDUCT.md).
