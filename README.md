# MindTheGapps for Android 17 (arm64)

This repository provides release packages of [MindTheGapps](https://github.com/MindTheGapps) for Android 17 (API 37) arm64 devices.

MindTheGapps packages the minimal Google applications and services required to use Google services on custom Android ROMs.

## Downloads

Download the latest release from the [Releases page](https://github.com/MindTheGapps/17.0.0-arm64/releases/latest).

Each release contains:

- `MindTheGapps-17.0.0-arm64-<timestamp>.zip` — the flashable GApps package
- `<package>.zip.sha256sum` — checksum file for package verification
- `release.x509.pem` — the release signing certificate

## Compatibility

- Android 17
- 64-bit ARM devices (`arm64-v8a`)

Check the README or documentation for your ROM before installation. Compatibility with unofficial ROMs or modified Android builds depends on the ROM implementation.

## Installation

1. Back up your device.
2. Download the latest package and checksum.
3. Reboot into a custom recovery.
4. Flash the MindTheGapps ZIP.
5. Wipe the **cache** partition or clear the recovery cache if recommended by your ROM.
6. Reboot the device.

For a clean installation, flash the ROM and MindTheGapps before the first boot. Avoid restoring incompatible system or app data.

## Verify the download

Download the `.zip.sha256sum` file and verify the archive:

```bash
sha256sum -c MindTheGapps-17.0.0-arm64-<timestamp>.zip.sha256sum
```

Alternatively, calculate the checksum directly:

```bash
sha256sum MindTheGapps-17.0.0-arm64-<timestamp>.zip
```

The resulting hash should match the SHA-256 value published alongside the package.

## Updating

Flash the latest MindTheGapps ZIP from recovery. It is generally recommended to:

- reboot cleanly before updating;
- flash GApps after updating the ROM if the ROM instructions require it;
- avoid combining GApps updates with unrelated system modifications.

## Troubleshooting

- **Package fails to flash:** verify the architecture and Android version, then check that the package was downloaded completely.
- **Google Play crashes:** collect recovery and Android logs, then report the issue with the ROM version and MindTheGapps build number.
- **Setup or backup restore problems:** perform a clean setup if possible and avoid restoring Android permission or backup data from an incompatible device.
- **Wi-Fi setup issues:** try the offline setup path or verify the ROM network configuration.

Create a [GitHub issue](https://github.com/MindTheGapps/17.0.0-arm64/issues) with:

- the MindTheGapps release filename;
- ROM name and build version;
- device model;
- exact installation steps;
- relevant logcat or recovery logs;
- whether the device was newly installed or upgraded.

## Related projects

- [MindTheGapps](https://github.com/MindTheGapps) — organization
- [vendor_gapps](https://github.com/MindTheGapps/vendor_gapps) — GApps vendor source
- [MindTheGapps for Android 15](https://github.com/MindTheGapps/15.0.0-arm64)
- [MindTheGapps for Android 16](https://github.com/MindTheGapps/16.0.0-arm64)

## Disclaimer

This repository distributes third-party software. Google application packages, services, and trademarks are owned by their respective owners. Use at your own risk and verify ROM and license compatibility before installation.
