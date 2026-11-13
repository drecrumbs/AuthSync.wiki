# Manual install on Chrome and Firefox

The Mac App Store is the intended way to install AuthSync. The Chrome load stays on developer mode, and Firefox removes the add-on when it quits. These steps load the extension yourself.

Download the zip from the [latest release](https://github.com/drecrumbs/AuthSync/releases/latest) and unzip it. You want the `extension` folder inside.

## Chrome

1. Open `chrome://extensions`.
2. Turn on **Developer mode**.
3. Click **Load unpacked** and choose the `extension` folder.

Current Chrome builds ignore a command-line `--load-extension` flag. Use **Load unpacked**, or Chrome for Testing.

## Firefox

1. Open `about:debugging#/runtime/this-firefox`.
2. Click **Load Temporary Add-on…**.
3. Choose `manifest.json` inside the `extension` folder.

A temporary add-on is removed when Firefox quits. Load it again the next time you start the browser.

Continue with [Using AuthSync](Using-AuthSync).
