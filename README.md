# Fastlane Automation Example

This repo scaffolds Fastlane metadata and lanes for Android (Supply) and iOS (Deliver/Precheck) per FASTLANE_AUTOMATION_GUIDE.md.

Quick start:
- Copy fastlane/.env.fastlane.example to fastlane/.env.fastlane and fill values.
- Add required Play Store images under fastlane/metadata/android/en-US/images/.
- Run iOS validation: `bundle exec fastlane ios validate_ios`
- Run Android validation: `SUPPLY_SKIP_SCREENSHOTS=1 SUPPLY_SKIP_IMAGES=1 bundle exec fastlane android validate_android`

Uploads:
- iOS metadata only: `bundle exec fastlane ios upload_ios_metadata`
- iOS build+metadata (set IOS_IPA_PATH): `bundle exec fastlane ios publish_ios`
- Place iOS screenshots under fastlane/screenshots/en-US/ (set DELIVER_OVERWRITE_SCREENSHOTS=1 to replace online)
- Android metadata only: `bundle exec fastlane android upload_android_metadata`
- Android build+metadata (set ANDROID_AAB_PATH or ANDROID_APK_PATH): `bundle exec fastlane android publish_android`

See FASTLANE_AUTOMATION_GUIDE.md for details and constraints.
