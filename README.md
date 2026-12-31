# Sketchteq Releases

Public release feed for Sketchteq in-app updates.

`latest.json` schema:
```json
{
  "versionCode": 233,
  "versionName": "v8.0.41-sketchteq",
  "changelog": "- What changed",
  "apkUrl": "https://github.com/Professorz1Botz/sketchteq-releases/releases/download/v8.0.41/sketchteq-release.apk",
  "sha256": "<lowercase sha256 of signed APK>",
  "sizeBytes": 146000000
}
```

The app verifies `sha256`, `packageName`, `versionCode`, and that the APK's signing certificate matches the installed app before launching the installer, so updates happen in place without uninstalling.
