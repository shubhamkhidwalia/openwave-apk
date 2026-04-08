# 🌊 OpenWave — Android APK Builder

This repo automatically builds an Android APK from the OpenWave web app using Capacitor.

## How it works
Capacitor wraps the live Railway web app inside a native Android WebView. No separate codebase — the backend and web app stay exactly the same. The APK just provides the native shell.

## Getting your APK (automatic)

**Push to main branch → GitHub Actions builds → APK is in Releases.**

1. Fork this repo (or push to your own GitHub)
2. Go to **Actions** tab → Wait ~5 minutes for build to complete
3. Go to **Releases** → Download `app-debug.apk`
4. Install on Android: Settings → Security → Unknown sources → tap the APK

## Building locally

Requirements: Node 20+, Java 17+, Android Studio with SDK

```bash
npm install
npx cap add android
npx cap sync android
npx cap open android          # Opens Android Studio
# Then: Build → Generate Signed APK (for release)
```

## Changing the server URL

Edit `capacitor.config.json`:
```json
"server": {
  "url": "https://your-railway-domain.up.railway.app"
}
```

Then re-sync and rebuild:
```bash
npx cap sync android
# rebuild via GitHub Actions or Android Studio
```

## Signing for Google Play Store

1. Generate keystore: `keytool -genkey -v -keystore openwave.jks -alias openwave -keyalg RSA -keysize 2048 -validity 10000`
2. Add to GitHub Secrets: `KEYSTORE_BASE64`, `KEY_ALIAS`, `KEY_PASSWORD`, `STORE_PASSWORD`
3. The workflow will auto-sign when these secrets are present

## Features in the APK
- All PWA features (messaging, voice notes, reactions, etc.)
- Native status bar with Netflix black
- Push notification support
- Microphone access for voice notes
- Auto-connects to OpenWave server
- Offline splash screen while connecting
