# Using AuthSync

Click the AuthSync toolbar button. Add the hostnames you want refreshed, and leave automatic refresh on.

If nothing refreshes, start with [Nothing refreshed](Nothing-refreshed).

## Watched domains

Add a hostname such as `atlassian.net` or `jira.company.com`. Subdomains match automatically, and pasting a full URL is fine. AuthSync only reloads tabs on hostnames in this list.

## When to refresh tabs

- **Right after I log in.** Other matching background tabs reload once, shortly after the login. This is the default.
- **When I open each tab.** Those tabs wait, and each one reloads when you switch to it or focus its window. A tab you never open is never reloaded, and your identity provider does not get a burst of requests.

The tab you are looking at is not reloaded by an automatic refresh. **Refresh matching background tabs** reloads the other matching tabs immediately, and still skips the tab you are looking at, tabs that are asleep, and tabs playing audio.

## Website access

AuthSync has to see tab URLs to know which tabs match your list, and it has to be allowed to reload them. Grant access for every website, or grant it per site for each watched hostname and for the identity provider those sites redirect through.

## Login hosts

Open **Login hosts** in the popup if a sign-in is not detected. Add the identity provider's hostname. It is then treated as a login page. You do not need a new build.

A manual reload of the tab you are looking at, on a watched domain, also counts as a sign-in.

## Advanced

Open **Advanced** in the popup. Changes apply immediately.

| Setting | Default |
| --- | --- |
| Wait after a login before refreshing | 1.5 seconds (0–30) |
| Pause between automatic refreshes | 10 seconds (0–600) |
| Also refresh the visible tab in other windows | off |

The wait gives the page you just landed on time to finish signing in before other tabs reload. The pause stops a second automatic refresh from following the first. A click on **Refresh matching background tabs** is never paused.

**Also refresh the visible tab in other windows** reloads the front tab of every window except the one you are using. The tab you are looking at is still left alone.

## Activity

Open **Activity** in the popup to see what AuthSync noticed and what it skipped. Entries are hostnames only. **Clear** removes them. Nothing in the log is sent anywhere.

## What to expect

- Tabs playing audio are not reloaded while they play. In **When I open each tab** they wait until you open them and they are quiet.
- Sleeping tabs are left to the browser.
- A tab that started loading after the new session was usable is left alone. A tab that started loading while the login was still finishing is refreshed.
- Reloading a tab drops unsaved form input in that tab. AuthSync limits that to background tabs on domains you added. **When I open each tab** narrows it further, to tabs you are about to open.
- A single-page app that renews a session without navigating the top frame is invisible to AuthSync. Use **Refresh matching background tabs** in that case.
- In **When I open each tab**, the front tab of the window you are already using waits until you leave it and come back.
