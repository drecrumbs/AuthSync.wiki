# Manual install on Safari

The Mac App Store is the intended way to install AuthSync. These steps build it yourself from the release zip.

Safari only loads a web extension from a native Mac app. Xcode's converter builds that app from the `extension` folder in the zip.

## Requirements

- macOS 13 or later
- [Xcode 15 or later](https://apps.apple.com/app/xcode/id497799835), free from the Mac App Store
- Safari 15.4 or later

## 1. Download and convert

Download the zip from the [latest release](https://github.com/drecrumbs/AuthSync/releases/latest) and unzip it. In Terminal, from the folder that contains `extension`:

```bash
xcrun safari-web-extension-converter ./extension \
  --project-location ./xcode \
  --app-name "AuthSync" \
  --bundle-identifier com.example.AuthSync \
  --macos-only \
  --no-open
```

Replace `com.example` with a prefix you control. Keep `AuthSync` as the last piece of the identifier, spelled the same way as `--app-name`. A mismatch makes the build fail with `Embedded binary's bundle identifier is not prefixed with the parent app's bundle identifier.`

The converter writes an Xcode project under `xcode/` and points it at `extension/`. It does not copy the extension files.

## 2. Build and run

1. Open `xcode/AuthSync/AuthSync.xcodeproj` in Xcode.
2. Select the **AuthSync (macOS)** scheme and press **Run** (⌘R).
3. The host app opens once. Quit it. Its only job is to register the extension with Safari.

If Xcode asks for a Team, choose your personal Apple ID team. That signs the app for your Mac.

## 3. Turn the extension on

1. In Safari, open **Safari ▸ Settings… ▸ Advanced** and tick **Show features for web developers**.
2. If this build is unsigned, open the **Develop** menu and choose **Allow Unsigned Extensions**. Safari resets that switch each time it restarts. A Development-signed app installed from `/Applications` does not need it.
3. Open **Safari ▸ Settings… ▸ Extensions**, tick **AuthSync**, and grant website access.

Choose **Always Allow on Every Website**, or **Always Allow** for each site you add and for its identity provider (`id.atlassian.com`, `login.microsoftonline.com`, `*.okta.com`, and so on). Safari may also show a permission banner the first time you visit a watched site. Click **Always Allow**.

Continue with [Using AuthSync](Using-AuthSync).
