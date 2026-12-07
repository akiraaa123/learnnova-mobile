# LearnNova – Android and iOS apps

A Capacitor shell that opens https://learn-nova.xo.je full screen in a native app
(with icon, splash screen and the website's own offline/service-worker support).
Web updates you upload to your host show up in the app instantly, with no store re-release.

Bundle ID: `com.learnnova.app`   Name: LearnNova   (change both in capacitor.config.json before publishing if you want)

## Android
**Quickest (no installs):** push this folder to a GitHub repo → Actions → "Build Android app" → Run.
Download the `LearnNova-debug-apk` artifact and share it. Phones install it by opening the APK
(allow "install unknown apps"). Fine for testing and direct sharing.

**Google Play ($25 one-time):** install Android Studio, then
```
npm install
npx cap sync android
npx cap open android
```
Build → Generate Signed Bundle (AAB) → upload to Play Console. Keep the keystore safe.

## iOS (needs a Mac with Xcode + Apple Developer account, $99/year)
```
npm install
npx cap sync ios
npx cap open ios
```
In Xcode: App target → Signing & Capabilities → pick your Team → Product → Archive →
Distribute (TestFlight for testers, App Store for public).
No Mac? Cloud builders such as Codemagic or Ionic Appflow can do the iOS build.

## Notes
- Apple (guideline 4.2) can reject apps that are just a website. LearnNova's accounts,
  offline lessons and quizzes help, but mention them in the review notes.
- If you change the site URL, update `server.url`, `allowNavigation` and
  `WKAppBoundDomains` in ios/App/App/Info.plist.
- Apply learnnova-app-patch.txt to the website so "Install app" buttons are hidden in the app.
