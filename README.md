# Farmer Ledger Android wrapper

This project packages the supplied `farm-ledger-phone.html` as an offline Android WebView app.

## Included behavior
- Local HTML app and localStorage data stay on the device.
- Backup/export uses Android's Save File picker.
- Restore uses the Android file picker.
- Mail, SMS, telephone, and WhatsApp links are handed to Android apps.

## Build in GitHub Actions
1. Create a private or public GitHub repository and upload the contents of this folder.
2. Push to the `main` branch, or open Actions → **Build Farmer Ledger Android** → **Run workflow**.
3. Download the `farm-ledger-android-build` artifact from the completed run.
4. It contains a debug APK for device testing and a release AAB output.

## Before Play Store publication
- The current application ID is `com.farmledger.app`. Change it in both `app/build.gradle` (`applicationId`) and the Java package/folder if you need a different unique ID. Choose carefully: the ID cannot be changed after the app is published.
- To sign the release AAB, create an upload keystore (`keytool -genkeypair -v -keystore upload-keystore.jks -keyalg RSA -keysize 2048 -validity 10000 -alias upload`). In GitHub repository Settings → Secrets and variables → Actions, add `ANDROID_KEYSTORE_BASE64` (the base64-encoded keystore), `ANDROID_KEYSTORE_PASSWORD`, `ANDROID_KEY_ALIAS`, and `ANDROID_KEY_PASSWORD`. The workflow signs the release AAB when these secrets are present. Keep the keystore and passwords private; never commit them. Enable Play App Signing in Play Console.
- Complete the Play Console store listing, privacy policy, data safety form, content rating, app access instructions, screenshots, and any required testing track before submission.

## Local build
Install Android Studio (with Android SDK 36) and JDK 17, open this folder, then build the `app` module. Or use Gradle 8.9: `gradle assembleDebug bundleRelease`.
