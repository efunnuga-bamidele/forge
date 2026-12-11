# Forge

Forge, a personal life coach app (`app.forgelife.coach`, version 1.1.0), packaged for Android with Capacitor.

> **Built app only.** The original source project (React + Vite) was lost with a reformatted laptop on 11 Dec 2026. What is saved here is the complete built web app recovered from the released APK, so Forge can still be run, hosted and repackaged, but the code in `dist/assets/` is minified. Future work should start a fresh source project and use this as the reference.

- `dist/`: the built app. Serve it with any static server (`npx serve dist`) and open it in a browser.
- `capacitor.config.json`: the Capacitor settings used for the Android build (`webDir: dist`).

## Repackage for Android
```bash
npm init -y && npm i @capacitor/core @capacitor/cli @capacitor/android @capacitor/local-notifications
npx cap add android && npx cap sync android
cd android && ./gradlew assembleRelease
```
