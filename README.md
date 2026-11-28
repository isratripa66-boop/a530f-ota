# a530f-ota

OTA feeds for unofficial LineageOS 24.0 (Android 17) on the Samsung Galaxy A8 2018
(SM-A530F, `jackpotlte`).

| Updater channel | Feed | Build variant |
| --- | --- | --- |
| Release (default) | [jackpotlte.json](jackpotlte.json) | `user` |
| Debug | [jackpotlte-debug.json](jackpotlte-debug.json) | `userdebug` |

On a ROM that includes the selector, open **Updater > Preferences > Update
channel**. The selection applies to manual and automatic checks. Updater offers
newer compatible builds, so returning from Debug requires a newer Release build.

Each feed is a JSON array of owner-signed OTA packages served by GitHub Releases.
Use an empty array when a channel has no eligible published builds. For Debug,
publish the signed full OTA as a GitHub prerelease using a `vNdebug` tag and the
matching `-owner-vNdebug-signed.zip` filename. Verify the uploaded asset's SHA-256
and size before updating the Debug feed. The signed ZIPs are distributed as
release assets because they exceed GitHub's ordinary file size limit.
