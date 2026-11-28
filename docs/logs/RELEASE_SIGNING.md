# gulp release signing and Android identity

Android release application ID: `com.kmab.gulp`. Android debug builds install as `com.kmab.gulp.debug`.
The Kotlin source package, manifest component resolution, namespace, and test packages now use `com.kmab.gulp`.

## Generate a private signing key ONCE

From the repository root in PowerShell, run (adjust the path to your JDK):

```powershell
& "D:/Code/java/jdk-21.0.12.1/bin/keytool.exe" -genkeypair -v -keystore build-key -storetype PKCS12 -alias gulp -keyalg RSA -keysize 3072 -validity 14600
```

Follow the interactive prompts to provide a strong password and certificate details. The file `build-key` will be created at the repository root. Keep this exact file for all future APK updates. Do **not** generate a different key for every release.

Create the local properties file:

```powershell
Copy-Item keystore.properties.example keystore.properties
notepad keystore.properties
```

Set `storePassword` and `keyPassword` to the real values you chose, and `keyAlias=gulp` (the alias used in the keytool command). If keytool only prompted for one password, both values are normally the same. Do not include quotation marks around property values.

Both `build-key` and `keystore.properties` are ignored by Git. The properties file stores passwords in plaintext. Protect your workstation and keep a secure backup of the key and its credentials. Keep both files out of Git, logs, and chat.

## Build

```powershell
./gradlew :app:testDebugUnitTest :app:lintDebug :app:assembleDebug -Dorg.gradle.java.home="D:/Code/java/jdk-21.0.12.1"
./gradlew :app:testDebugUnitTest :app:lintDebug :app:assembleRelease -Dorg.gradle.java.home="D:/Code/java/jdk-21.0.12.1"
./gradlew :app:assembleRelease :app:bundleRelease -Dorg.gradle.java.home="D:/Code/java/jdk-21.0.12.1"
```

A release requires both signing files and all three properties. Branch and pull request builds use debug signing.

## GitHub tag releases

Pushing a tag publishes signed APKs for armeabi-v7a, arm64-v8a, x86, x86_64, and universal after CI passes. The release job reads two encrypted repository Actions secrets. Set `RELEASE_KEYSTORE_BASE64` to the base64 encoding of the complete `build-key` file and `RELEASE_PROPERTIES_BASE64` to the base64 encoding of the complete `keystore.properties` file. To reproduce the release APK set locally, run `./gradlew :app:assembleRelease -PsplitApks=true`.

The local build commands without `-PsplitApks=true` produce these files:
- `app/build/outputs/apk/release/app-release.apk`
- `app/build/outputs/bundle/release/app-release.aab`

## Verify the signature and preserve upgrade compatibility

```powershell
& "D:/Code/java/jdk-21.0.12.1/bin/keytool.exe" -list -v -keystore build-key -alias gulp
# Replace the SDK path/build-tools version as necessary:
& "D:/Code/android-sdk/build-tools/35.0.0/apksigner.bat" verify --verbose --print-certs app/build/outputs/apk/release/app-release.apk
```

Preserve the keystore and alias, keep `applicationId` identical (`com.kmab.gulp`), and increment `versionCode` for each published update. A package installed as `app.gulp.android` **cannot** be updated in-place by the new `com.kmab.gulp` package; it is a different Android application identity, so existing locally stored records don't migrate automatically. A debug installation (`com.kmab.gulp.debug`) also does not update in place to the release ID.

For Google Play App Signing, this key can be used as your upload key if you opt in; Google may manage a distinct app-signing key for store-distributed APKs. Read the Play Console instructions before distributing independently signed APKs alongside Play downloads.

Official Android signing guide: https://developer.android.com/studio/publish/app-signing
