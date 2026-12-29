# Ludo Fam King – Play Store Release Checklist (Hindi)

## Project status
- Android Studio source project included.
- Offline WebView game included.
- App ID: `com.ludofamking.game`
- Target SDK: 36 (Android 16); minimum SDK: 23.
- Version: 1.0.0 (versionCode 1).
- Online multiplayer is NOT included.
- Compiled APK/AAB is NOT included: this build environment has no Android SDK or Gradle.
- Play Store approval is NOT guaranteed.

## Required before public release
1. Open this folder in Android Studio.
2. Install Android SDK Platform 36 and compatible JDK 17.
3. Sync Gradle and resolve any toolchain updates.
4. Build a debug APK and install it on real Android devices.
5. Test 2-, 3-, and 4-player games, turns, sixes, captures, home finish, restart, back navigation, resume, and saved data.
6. Fix all crashes, UI issues, and game-rule defects. This remains a prototype until gameplay is fully verified.
7. Replace placeholders in `PRIVACY_POLICY_DRAFT.html` and host it at a stable public HTTPS URL.
8. Use `play_store_assets/play_store_icon_512.png` (512×512) and review `play_store_assets/feature_graphic_1024x500.png` (1024×500 draft); prepare real-device screenshots, support email, and accurate store descriptions.
9. Complete Play Console app content, Data safety, target audience, content rating, ads declaration, app access, and required forms truthfully.
10. Generate a signed Android App Bundle (AAB) with a release signing key; securely back up the key.
11. Run internal testing and fix issues.
12. Submit for Google review. Only Google can approve and publish the app.

## Important
- Do not claim online multiplayer, chat, cloud saves, ads, or cash prizes; they are not present.
- A policy draft is not a hosted privacy-policy URL.
- An adult parent/guardian should handle developer-account and legal/account steps where required. Do not bypass age or identity checks.
