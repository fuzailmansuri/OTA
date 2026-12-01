# VoltageOS OTA Repository (`asteroids`)

This repository hosts OTA metadata and changelogs for **Nothing Phone (3a) (`asteroids`)** running **VoltageOS**, consumed by `com.voltage.updater`.

## Files

- `asteroids.json` — OTA feed consumed by `updater_server_url`.
- `changelog_asteroids.txt` — Device changelog consumed by `menu_changelog_url`.

## `asteroids.json` Schema

```json
{
  "response": [
    {
      "maintainer": "fruitzail",
      "oem": "Nothing",
      "device": "asteroids",
      "filename": "VoltageOS-<version>-asteroids-<date>-UNOFFICIAL.zip",
      "download": "https://github.com/fuzailmansuri/OTA/releases/download/<tag>/<filename>",
      "timestamp": 1764600000,
      "md5": "<md5sum>",
      "size": 1234567890,
      "version": "<version>"
    }
  ]
}
```

## Publishing a Release

1. Upload the OTA `.zip` to [GitHub Releases](https://github.com/fuzailmansuri/OTA/releases):
   ```bash
   gh release create <tag> <path/to/VoltageOS-*.zip> --repo fuzailmansuri/OTA --title "<tag>" --notes-file changelog_asteroids.txt
   ```
2. Update `asteroids.json` with the build's `ro.system.build.date.utc` (`timestamp`), `md5sum`, byte `size`, `filename`, `version`, and the release asset `download` URL.
3. Update `changelog_asteroids.txt`, commit, and push to `main`.
