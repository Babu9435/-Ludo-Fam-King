# Ludo Fam King – Build Status

## Included in this source package
- Android Studio project (Kotlin Activity + bundled offline game HTML)
- App ID: `com.ludofamking.game`
- Target SDK 36; minimum SDK 23
- Royal-themed home screen and local pass-and-play mode
- 2/3/4 player selection
- Dice, pawn movement, capture on non-safe squares, home lanes and winner tracking (prototype implementation; requires device QA)
- Local profile, coins, daily reward, spin and history
- Custom generated Ludo Fam King launcher artwork installed at all Android density sizes; 512×512 Play Store icon and 1024×500 feature-graphic draft included.
- Privacy-policy draft

## Not complete / not claimed
- No compiled APK or AAB is included. This execution environment has Java and Node.js but no Android SDK or Gradle installation, so an Android build could not be run here.
- No online multiplayer server or matchmaking is included.
- Gameplay needs full QA on real Android devices before public release; this package is not certified as a complete official-rules implementation.
- Privacy policy contains developer/support placeholders and must be completed and hosted publicly.
- Play Store review/approval is not guaranteed.

## Build in Android Studio
1. Install current Android Studio, Android SDK Platform 36, and JDK 17.
2. Open this project folder and let Gradle sync.
3. Build and test a debug APK on real devices.
4. Fix all gameplay, layout, accessibility and lifecycle issues.
5. Complete the privacy policy and Play Console declarations.
6. Use **Build > Generate Signed Bundle / APK** to create a signed release AAB. Keep the signing key secure.
7. Run internal testing before requesting Play review.
