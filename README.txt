NLK DP SHOP — Flutter V1.0 starter
==================================

Included:
- Red & black Flutter UI
- Login and registration screen mockup
- Home screen with Wallet at the top
- TikTok, Telegram, Stars/Premium service cards
- Wallet/deposit mockup
- Bonus, profile, and history screens
- GitHub Actions workflow to build an Android APK

IMPORTANT:
This is a FRONT-END STARTER / UI DEMO. It is not connected to the existing
Python/Flask backend yet. Login currently opens the demo app; sample balance
and local demo history are not real customer/account data. Deposit, payment,
order submission, bonus approval, notifications, and Owner management must
not be used for real transactions until secure backend APIs are implemented
and tested.

Build APK free with GitHub Actions:
1. Create a GitHub repository and upload this folder's contents to its main branch.
2. Open Actions tab.
3. Select "Build NLK DP SHOP APK".
4. Tap "Run workflow" (or push a commit to main).
5. Wait for the workflow to finish.
6. Open the completed workflow run > Artifacts > nlk-dp-shop-release-apk.
7. Download and extract the artifact to get app-release.apk.
8. Install on Android. If Android blocks it, allow installation from that source.

Local build (requires Flutter SDK):
  flutter create . --project-name nlk_dp_shop --platforms android
  flutter pub get
  flutter build apk --release

Next development step:
Connect this Flutter app to a secure API backend. Do not put bot tokens,
owner passwords, database credentials, or other secrets inside the APK.
Use HTTPS, server-side authorization, hashed passwords, and owner-only
approval endpoints. Keep the database on persistent storage / managed DB.