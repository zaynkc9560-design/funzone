# FunZone — Mini Games

Included:
- Tic Tac Toe (vs computer)
- Memory Match
- Snake Rush (keyboard/touch controls)
- 2048 Block Puzzle (buttons + keyboard)
- Ping Pong (mouse/touch paddle)

## Run locally
Open `index.html` in a modern browser. Some PWA/offline features require HTTPS or localhost.

## Publish free as a web app
1. Create a free GitHub account.
2. Create a public repository named `funzone`.
3. Upload `index.html`, `manifest.webmanifest`, and `sw.js`.
4. In repository Settings → Pages, deploy from the main branch.
5. Share the generated GitHub Pages URL.

Alternative: deploy the folder using a free static hosting provider that supports HTTPS.

## Install on Android
Open the published HTTPS URL in Chrome → menu (⋮) → Install app / Add to Home screen.

## Android APK
This project is a responsive installable PWA, not a compiled APK. To produce a signed APK/AAB, package the hosted PWA with a trusted Android wrapper such as PWABuilder or a Capacitor Android project, then build/sign it in Android Studio. Play Store publishing requires a developer account and compliance with current Play policies.

## Monetization
Add Google AdMob only after creating a native Android build and integrating the official SDK. For the web version, use a supported web-ad platform only after reviewing its eligibility and policies. Keep ads unobtrusive and never show ads during active gameplay. No cash wagering, entry fees, or cash prizes are included.
