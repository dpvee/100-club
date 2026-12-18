# 100 Club – iPhone fitness tracker

A static, mobile-friendly fitness tracker. The app code is hosted; logs and targets are stored locally in the browser on the device.

## Included
- Daily press-up, pull-up, squat and run totals
- Daily calorie total from your external tracker
- Optional bodyweight and notes
- Configurable targets
- Daily completion score and recent history
- Weekly exercise totals
- JSON export/import backup
- PWA manifest and service worker for home-screen installation and offline app shell

## Publish free with GitHub Pages
1. Sign in to GitHub and create a **public** repository named `100-club`.
2. Upload `index.html`, `manifest.json`, `sw.js` and `icon.svg` to the repository root.
3. Open the repository's **Settings → Pages**.
4. Under Build and deployment, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
5. Wait for GitHub Pages to publish the site. Open the URL GitHub shows.

## Add to iPhone
1. Open the published URL in Safari (not an in-app browser).
2. Tap Share → Add to Home Screen.
3. Enable “Open as Web App” if shown, then tap Add.

## Data storage and backup
- Data is stored in this browser's local storage, on this device.
- The hosted site does not receive your workout or nutrition logs.
- Do not use Private Browsing for your regular log.
- Export a JSON backup regularly. Import it on the same device after a browser reset, or on a replacement device.
- If Safari website data is cleared, local records can be lost.

## Defaults
100 press-ups, 100 pull-ups, 100 squats, 3 km run and 2,400 kcal. These are editable in Settings. The calorie target is a placeholder, not a personalised nutrition recommendation.

## Notes
This is a static web app, not a native App Store app. GitHub Pages is free for public repositories, subject to GitHub Pages usage limits and terms.
