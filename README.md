# StillPoint

Focus timer, app / Reels / Shorts / website blocker, habit tracker and widgets for Android 8.0+.
All data stays on the phone.

## Install (first time only)
1. Install `StillPoint-v1.3.apk` (from this repo) on the phone. If Play Protect blocks it, install from a laptop: `adb install StillPoint-v1.3.apk`.
2. Open StillPoint → tap the red banner → Accessibility → StillPoint blocker → on.
   Greyed out? Settings → Apps → StillPoint → ⋮ → **Allow restricted settings**, then try again.
3. ⚙ Settings → Permissions: turn on Usage access and Notifications.

After this, new versions show up as an **Update available** card on the Focus screen.

## How updates work
- The app reads `https://arpitmalode.github.io/StillPoint/latest.json` when it's opened (at most once an hour), or on demand from ⚙ Settings → Check for updates.
- `latest.json` is signed with `stillpoint-update-key.pem` (ECDSA P-256). The app only trusts it if the signature matches the public key built into the app.
- The APK must match the SHA-256 in `latest.json`, carry the package name `com.arpit.stillpoint` and the promised version code. Android also checks it's signed with the same `keystore.jks`.
- The first update asks once to "Allow from this source" so StillPoint can install updates.

## GitHub Pages (one-time)
Repo → Settings → Pages → Source: **Deploy from a branch** → Branch **main**, folder **/ (root)** → Save.
The repo must be public for Pages on a free account. Nothing secret is in it.

## Releasing a new version
1. Bump `versionCode` / `versionName` in `app/build.gradle`.
2. `./build.sh` (needs `android-sdk-build-tools android-sdk-platform-23 apksigner zipalign` and `keystore.jks` next to it).
3. `python3 tools/publish.py --key stillpoint-update-key.pem --apk StillPoint-vX.Y.apk --version-code N --version-name X.Y --notes "…" -o latest.json`
4. Upload the new APK and `latest.json` to the repo root. Delete the previous APK.

## Keys: never upload these
- `keystore.jks`: signs the APK. Lose it and phones won't accept updates (you'd have to uninstall, losing data).
- `stillpoint-update-key.pem`: signs `latest.json`. Anyone who has it could push a fake update.
Both are in `.gitignore`. Keep copies offline.

## Notes
- Reels / Shorts / browser URL bars are found by view IDs (`BlockerService.java`). App updates from Instagram / YouTube / Chrome can rename them.
- UPI apps (GPay, BHIM) refuse to work while a non-Play-Store app has Accessibility on. Use the Accessibility volume-key shortcut to toggle the blocker off while paying.
- Strict mode closes Settings during a session; any focus session closes the uninstall screen. Neither can stop an uninstall from a computer.
