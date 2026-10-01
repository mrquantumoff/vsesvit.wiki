Sync keeps your bookmarks, history, open tabs, extensions and settings the same on every device where you use Vsesvit. This page covers sync from the browser's side. To run your own server, see [[Sync server setup|Sync-Server-Setup]].

## Turn it on

1. Open Settings, then **Sync**, right after General.
2. **Sync server** shows the server this device uses. The default is `https://vsesvit-service.mrquantumoff.dev`. To use another one, such as your own, enter its address. You can change it only while signed out.
3. Click **Sign In**. A new tab opens on the sync server, which sends you on to its sign-in page.
4. Sign in there. The tab says you can close it, and Settings shows who you're signed in as.

The first-run welcome offers the same step, so a new install can sign in right away, or skip it.

Sign in with the same account on each device. Your first sync uploads everything on this device and downloads everything from the others. After that, only changes move.

## What syncs

| Type | What it covers |
|---|---|
| Bookmarks | Bookmarks, folders and their order |
| History | Pages you visited, and history you deleted |
| Open tabs | Each device's open windows and tabs, listed on your other devices |
| Extensions | Installed extensions, and the data they keep in `storage.sync` (Linux only) |
| Settings | Preferences, search engines and site permissions |

Under **Sync**, **Sync everything** is on by default. Turn it off to choose types one by one. The choice is per device: a device that doesn't sync bookmarks neither sends nor receives them. If you turn a type back on later, that device uploads what changed there meanwhile and downloads what it missed.

Some things never sync because they belong to one device, such as the download folder, hardware acceleration, update settings, and the sync server itself.

## When it syncs

- About 10 seconds after you change something: a bookmark, a setting, a visited page.
- Every minute, to pick up changes from your other devices.
- When you quit, if you changed something since the last sync. Vsesvit waits at most 3 seconds for it and never holds up quitting longer.
- When you click **Sync Now**.

Settings shows when this device last synced, and why if a sync failed.

## Tabs from other devices

Your other devices' open tabs appear in History, under **Tabs from other devices**. Each device shows its name and when it last synced, then its tabs. Click a tab to open it here. A device that hasn't synced for 14 days drops off the list.

A device's name comes from its `device.name` preference, or its computer name when that's empty.

## Sign out, and delete your data from the server

- **Sign Out** signs this device out. Everything stays on this device and on the server. Your provider is asked to revoke this device's sign-in if it supports that.
- **Delete Data on Server…** deletes everything the server holds for your account, after asking you to confirm, and signs this device out. Your data stays on this device and on your other devices. A device uploads everything it holds again only when it next signs in. So to put your data back on the server, sign in again here or on another device.

## Where your sign-in is kept

Vsesvit keeps this device's sync session in the profile, encrypted with a key that only this device's user account can use:

- **Windows:** the key is protected by DPAPI, tied to your Windows account.
- **Linux:** the key lives in the system keyring (GNOME Keyring or KWallet) as "Vsesvit Safe Storage".
  - Without a keyring, for example on a minimal desktop, the key is kept in the profile instead, as Chrome does, and moves into the keyring once one is available.
  - If the keyring is locked and you dismiss its unlock prompt, Settings says the keyring is locked. Unlock it and sync resumes.

## When something goes wrong

| Settings says | What to do |
|---|---|
| Sign in again to keep syncing | The server ended this device's session: it was signed out elsewhere, or went unused too long. Click **Sign In**. |
| Sync failed: could not reach … | The server or your connection is down. Sync retries every minute. |
| Sync failed: the server answered 507 | Your account is over the server's storage quota. Ask whoever runs the server. |
| The system keyring is locked | Unlock your keyring (Linux) and click **Sync Now**. |
| Not signed in, with an error about the sign-in | The sign-in was cancelled or refused at the provider. Try again. |
