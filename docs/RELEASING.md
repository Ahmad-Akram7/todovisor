# Publishing a signed TodoVisor APK

The release workflow builds the optimized `release` variant, runs unit tests, Kotlin style checks and Android lint, verifies the APK signature, and publishes the APK as a GitHub Release asset.

## One-time signing setup

Create a long-lived Android release keystore and keep a private backup. The keystore must never be committed to this repository. The same keystore must be used for every later update or Android will reject an in-place update.

Add these three repository Actions secrets under **Settings → Secrets and variables → Actions**:

- `TODOVISOR_KEYSTORE_BASE64`: Base64 encoding of `todovisor.jks`.
- `TODOVISOR_STORE_PASSWORD`: keystore password.
- `TODOVISOR_KEY_PASSWORD`: key password for alias `todovisor`.

The alias is fixed as `todovisor` in `app/build.gradle.kts`.

On Linux, encode the keystore with:

```sh
base64 -w 0 todovisor.jks
```

On Windows PowerShell:

```powershell
[Convert]::ToBase64String([IO.File]::ReadAllBytes("todovisor.jks"))
```

On macOS:

```sh
base64 < todovisor.jks | tr -d '\\n'
```

Do not paste the keystore or passwords into issues, commits, workflow files, or chat messages.

## Existing official TodoVisor installations

This fork keeps the original application ID, `com.todovisor`, but its release APK will be signed with a different private key from the upstream developer's APK. Android will not install it as an in-place update over the upstream-signed app. If the upstream app is installed, you must uninstall it before installing this fork's first release; uninstalling clears the app's local recent-file history and folder grants. Decide before publishing if a separate application ID is preferred instead.

## Publish the first release

1. Open the repository's **Actions** tab.
2. Select **Publish TodoVisor APK** and choose **Run workflow**.
3. Keep the tag as `v2.15` for the first release.
4. The workflow creates the tag/release and attaches the signed `app-release.apk`.

The workflow stops before publishing if any signing secret is missing or if tests, lint, signing, or APK verification fail.
