# Nothing refreshed

When a sync does not happen, check website access, which tab you reloaded, login hosts, and Activity, in that order.

## Website access

Website access has to cover every watched hostname and the identity provider those sites redirect through. Per-site access that omits the identity provider hides the sign-in. **Always Allow on Every Website** covers both.

## The tab you are looking at

A reload of the tab you are looking at, on a watched domain, counts as a sign-in. A reload in a background tab does not.

## Login hosts

If the sign-in host was not recognized, open **Login hosts** and add that hostname. Subdomains match. You do not need a new build.

## Activity

Open **Activity**. Entries are hostnames only. They explain a skip: not the tab you are looking at, automatic refresh off, still inside the pause between refreshes, or the tab is playing audio.

The rest of the settings are in [Using AuthSync](Using-AuthSync).
