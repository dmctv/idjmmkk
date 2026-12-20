# Hello Apple

A minimal SwiftUI project with iOS and Apple TV (tvOS) targets. Both display **Hello**. GitHub Actions currently builds and distributes the iOS target only; tvOS workflows are paused.

## Build in Xcode

Open `HelloApple.xcodeproj` on a Mac with Xcode. Choose the `iOS` or `tvOS` scheme and a simulator to run the app. Both targets use Bundle ID `com.dmc.gbnbydmc`.

## Export Ad Hoc `.ipa` files for sideloading

The `Build and export Apple apps` workflow builds the iOS simulator on pushes and pull requests. For an iOS device-installable IPA:

1. Enroll in the Apple Developer Program.
2. In Apple Developer **Certificates, Identifiers & Profiles**, register the explicit App ID `com.dmc.gbnbydmc`.
3. Register every iPhone/iPad that will install the app. Create an **Ad Hoc** iOS profile using the App ID, Apple Distribution certificate, and registered devices.
4. Export the Apple Distribution certificate as a password-protected `.p12` from Keychain Access.
5. Base64-encode the `.p12` and `.mobileprovision` file. Add the values under repository **Settings → Secrets and variables → Actions → New repository secret**:

   | Secret | Value |
   | --- | --- |
   | `APPLE_TEAM_ID` | Apple Developer Team ID |
   | `IOS_P12_BASE64` | Base64 of distribution `.p12` |
   | `IOS_P12_PASSWORD` | `.p12` export password |
   | `IOS_ADHOC_PROFILE_BASE64` | iOS Ad Hoc profile, Base64 encoded |
   Do not commit signing files or passwords to the repository.

6. Open **Actions → Build and export Apple apps → Run workflow**. Download `iOS-AdHoc-IPA` from the completed workflow's Artifacts.
7. Install on registered devices with Apple Configurator or a compatible device-management service. The profile must include each device. Update the profile secret when the registered device list changes.

## Upload to TestFlight

The separate `Upload to TestFlight` workflow archives, exports, and uploads the iOS target. TestFlight requires an App Store Connect distribution profile; the Ad Hoc profile above cannot be used for this workflow. tvOS upload is paused for now.

### One-time setup

1. In App Store Connect, create an app record with Bundle ID `com.dmc.gbnbydmc` and add the tvOS platform to the same app record if it is not already listed.
2. In Apple Developer, create an **App Store Connect** provisioning profile for iOS using `com.dmc.gbnbydmc` and the Apple Distribution certificate. This profile does not need registered test devices.
3. In **App Store Connect → Users and Access → Integrations → App Store Connect API**, create an API key with the **App Manager** role. Download its `.p8` private key when prompted, and record the Key ID and Issuer ID.
4. Add these repository variables under **Settings → Secrets and variables → Actions → Variables**:

   | Variable | Value |
   | --- | --- |
   | `APPSTORE_ISSUER_ID` | Issuer ID shown in App Store Connect API settings |
   | `APPSTORE_API_KEY_ID` | API key's Key ID |

5. Add these repository secrets under **Settings → Secrets and variables → Actions → Secrets**:

   | Secret | Value |
   | --- | --- |
   | `APPLE_TEAM_ID` | Apple Developer Team ID |
   | `IOS_P12_BASE64` | Base64 of password-protected Apple Distribution `.p12` |
   | `IOS_P12_PASSWORD` | `.p12` export password |
   | `IOS_APPSTORE_PROFILE_BASE64` | iOS App Store Connect profile, Base64 encoded |
   | `APPSTORE_API_PRIVATE_KEY` | Full text of the downloaded `.p8` key |

   Reuse the same distribution certificate secrets used for Ad Hoc if they belong to the same Apple team. Keep the `.p8` private key secret and never commit it to the repository.

### Each upload

1. Open **Actions → Upload to TestFlight → Run workflow**.
2. Wait for the iOS job to finish uploading. The workflow assigns a unique build number, but does not submit builds for beta review or invite testers.
3. In App Store Connect, open the app's **TestFlight** tab, choose the iOS build, complete any required compliance and test information, and assign it to an internal or external tester group.
4. Internal testers can use eligible App Store Connect accounts. External testing may require TestFlight Beta App Review before testers can install the build.
5. Testers accept the invitation and install the app using Apple's TestFlight app.

## Encode files as Base64

On macOS/Linux:

```sh
base64 -i distribution.p12 | tr -d '\n'
base64 -i profile.mobileprovision | tr -d '\n'
```

In PowerShell:

```powershell
[Convert]::ToBase64String([IO.File]::ReadAllBytes("distribution.p12"))
[Convert]::ToBase64String([IO.File]::ReadAllBytes("profile.mobileprovision"))
```

## Notes

- Simulator `.app` builds cannot be installed on physical devices.
- Personal Team development installs are separate from Ad Hoc and TestFlight distribution.
- The iOS and tvOS targets remain in the Xcode project and share Bundle ID `com.dmc.gbnbydmc`; GitHub Actions currently handles iOS only.
