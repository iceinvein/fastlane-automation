# Fastlane Store Automation

A concise, reusable guide to automate Google Play and App Store metadata, assets, and validations with Fastlane. See [FASTLANE_AUTOMATION_GUIDE.md](./FASTLANE_AUTOMATION_GUIDE.md) for details and constraints.

## Quick start

- Copy fastlane/.env.fastlane.example to fastlane/.env.fastlane and fill values.
- Add required Play Store images under fastlane/metadata/android/en-US/images/.
- Run iOS validation: `fastlane ios validate_ios`
- Run Android validation: `SUPPLY_SKIP_SCREENSHOTS=1 SUPPLY_SKIP_IMAGES=1 fastlane android validate_android`

## Uploads

- iOS metadata only: `fastlane ios upload_ios_metadata`
- iOS build+metadata (set IOS_IPA_PATH): `fastlane ios publish_ios`
- Place iOS screenshots under fastlane/screenshots/en-US/ (set DELIVER_OVERWRITE_SCREENSHOTS=1 to replace online)
- Android metadata only: `fastlane android upload_android_metadata`
- Android build+metadata (set ANDROID_AAB_PATH or ANDROID_APK_PATH): `fastlane android publish_android`
