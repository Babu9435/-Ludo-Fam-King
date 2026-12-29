LUDO FAM KING - ANDROID STUDIO PROJECT

Yeh Android app ka source project hai. Isme pehle se bana hua offline HTML game Android WebView ke andar chalta hai.

BUILD KARNE KE LIYE:
1. Android Studio install karke project folder Ludo_Fam_King_Android_Studio_Project open karein.
2. Android SDK Platform 36 aur JDK 17 install hone dein.
3. Gradle sync complete hone dein.
4. Test ke liye Build > Build Bundle(s) / APK(s) > Build APK(s).
5. Play Store ke liye Build > Generate Signed Bundle / APK chunein aur Android App Bundle (AAB) banayein.

IMPORTANT LIMITATIONS:
- Is environment me Android SDK/Gradle installed nahi tha, isliye compiled APK/AAB generate ya device par test nahi kiya gaya.
- Yeh wrapper current offline prototype ko app ke roop me chalata hai; isse complete official Ludo rules wala production game na samjhein.
- Online multiplayer, matchmaking, server, anti-cheat, proper game testing, privacy policy hosting, store screenshots/listing aur Play policy review abhi baaki hain.
- Project targetSdk 36 par set hai; Google Play ki current new-app target requirement Android 16 / API 36 hai. Policy badal sakti hai.
- App internet permission nahi maangta aur game locally chalta hai. Agar future me online features/analytics/ads jodein to privacy disclosures aur permissions ko dobara review karna hoga.

Play Store par publish karne ke liye eligible adult account holder/parent or guardian ko developer account, identity checks, signing key aur Play Console steps handle karne honge. Kisi bhi age/account rule ko bypass na karein.


RELEASE PREPARATION FILES:
- PRIVACY_POLICY_DRAFT.html: replace placeholders and host publicly over HTTPS.
- PLAY_STORE_RELEASE_CHECKLIST_HI.md: release/testing checklist.
- Custom Ludo Fam King icon installed in all launcher density folders.
- Play Store 512×512 icon and 1024×500 feature graphic draft are in play_store_assets/.

BUILD after installing Android Studio + SDK 36 + JDK 17:
- Debug: ./gradlew assembleDebug
- Release bundle: ./gradlew bundleRelease (configure signing first).
No compiled APK/AAB or signing key is included.
