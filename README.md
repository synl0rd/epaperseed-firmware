# NTL Launcher firmware releases

Firmware images for the NTL Launcher on the Seeed reTerminal Sticky (ESP32-S3).
Devices update themselves over the air: they read
`releases/latest/download/manifest.json` and install a newer version after
verifying its SHA-256, image structure and version. A new firmware that does not
start correctly is rolled back automatically.

Each release contains:

- `ntl_launcher-<version>.bin`: the application image (OTA slot).
- `manifest.json`: `version`, `url`, `sha256`, `size` and `notes`.

The source code is kept in a separate private repository.
