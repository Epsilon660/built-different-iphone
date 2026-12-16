# Built Different for iPhone

A free workout tracker that runs fully offline on your iPhone. No account, no ads, no paywall. Your data stays on your phone.

## Put it on your iPhone (one time, about 10 minutes)

GitHub Pages hosts the app for free. After you open it once, it works with no signal.

1. In the Files app, tap `built-different-iphone.zip` to unzip it. You get a folder with 8 files.
2. In Safari, sign in at github.com (a free account works).
3. Tap **+** (top right), then **New repository**. Name it `built-different-iphone`, set it to **Public**, and tap **Create repository**.
4. Tap **uploading an existing file**. Tap **choose your files** and select all 8 files from the unzipped folder:
   `index.html`, `sw.js`, `manifest.webmanifest`, `apple-touch-icon.png`, `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`, `README.md`.
   Then tap **Commit changes**.
5. In the repository, open **Settings**, then **Pages**. Under **Branch** pick `main` and `/ (root)`, then tap **Save**.
6. Wait about a minute, then open `https://YOUR-GITHUB-NAME.github.io/built-different-iphone/` in **Safari**.
7. Tap the **Share** button, then **Add to Home Screen**, then **Add**.

Open it from the new Home Screen icon. From then on it opens full screen like an app and works with no signal.
Only the app code is on GitHub. Your workouts are never uploaded anywhere.

Important: always use the Home Screen icon. Safari can delete data for websites you don't open for 7 days, but it keeps the data of apps added to the Home Screen.

## Bring your workouts over

- **From Strong:** export your data from Strong as a CSV and save it to Files. In Built Different: Workout tab > Import from Strong, then pick the file.
- **From the Android app:** in the Android app go to Profile > Settings > Export backup and save it somewhere your iPhone can reach (Google Drive, email). On the iPhone: Profile > Settings > Restore backup.

## Backups

Profile > Settings > Export backup opens the Share sheet. Pick **Save to Files** (or iCloud Drive). Restore backup brings it all back on a new phone.

## iPhone limits to know

- **Rest timer alerts** play while the app is on screen. iPhone pauses web apps in the background, so a locked phone won't alert you. Keep screen on (Settings) holds the screen awake during a workout.
- **No vibration.** iPhone doesn't let web apps vibrate. The beep is muted when your iPhone is on silent.

## Updating later

Never rename the repository. The address would change and the installed app would stay stuck on the old one.

Upload the new `index.html` (and `sw.js` if it changed) to the same GitHub repository. The app picks up the new version the next time you open it with signal. Your data is not touched.
