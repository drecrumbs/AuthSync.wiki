# AuthSync

**Re-login once, refresh everywhere.**

When a Jira, Confluence, or internal-tool session expires, you log in again and then reload every other stale tab by hand. AuthSync watches the hostnames you choose. After you sign in, or reload, in one tab, it reloads the other matching tabs in the background and leaves the tab you are using alone.

If a sync does not happen, start with [Nothing refreshed](Nothing-refreshed).

AuthSync does not read page content, cookies, or passwords, and it does not send your browsing anywhere.

## Download

[![Download on the Mac App Store](mac-app-store-badge.png)](https://apps.apple.com/us/app/authsync-tabs/id6830382187)

The [Mac App Store](https://apps.apple.com/us/app/authsync-tabs/id6830382187) is how AuthSync is installed, and that install remains after a restart.

## Manual install

These steps install the extension yourself, instead of from the Mac App Store. Download the [latest extension zip](https://github.com/drecrumbs/AuthSync/releases/latest) and unzip it. Inside is an `extension` folder.

The Chrome load stays on developer mode, and Firefox removes the add-on when it quits.

- [Safari](Manual-install-on-Safari) on macOS. Xcode builds the small host app Safari requires.
- [Chrome and Firefox](Manual-install-on-Chrome-and-Firefox). Load the unzipped `extension` folder directly.

Then [add your sites](Using-AuthSync).

## Privacy

Settings and a hostname-only activity log stay on your computer. Read the [privacy policy](https://drecrumbs.github.io/AuthSync/legal/privacy-policy.html), or the short [privacy page](Privacy) in this wiki.
