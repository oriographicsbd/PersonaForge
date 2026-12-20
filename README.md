# PersonaForge
Fictional name generator demo for Telegram Mini Apps and Android.

## Android APK via GitHub Actions
1. Upload the full contents of this project to a GitHub repository on branch `main`.
2. Open the repository's Actions tab and run `Android APK`.
3. Download the `PersonaForge-debug-apk` artifact from a successful workflow run and extract the APK.

## Local build
Requires Node 20, Java 17 and Android SDK.

```bash
npm install
npm run build
npx cap add android
npx cap sync android
cd android
./gradlew assembleDebug
```

## Telegram
Host the contents of `public/` on a public HTTPS static host, then configure the bot's menu button with BotFather `/setmenubutton`. Do not publish bot tokens.

All generated name combinations are fictional and are not verified identities. Do not use them to impersonate real people or bypass identity checks.
