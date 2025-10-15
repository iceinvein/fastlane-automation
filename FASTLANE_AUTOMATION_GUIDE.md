# Fastlane Store Automation: A Practical Setup Guide

A concise, reusable guide to automate Google Play and App Store metadata, assets, and validations with Fastlane. Written to be CI-friendly and non-interactive.

## Goals

- Automate listing validation and uploads
- Avoid interactive prompts (teams/auth)
- Drive everything via environment variables

---

## Prerequisites

- Fastlane installed (local or CI)
- Google Play Console service account JSON with access to your app
- App Store Connect account or API key (for non-interactive auth)

---

## Metadata layout

### Google Play (Supply)

Folder per locale under `fastlane/metadata/android/<locale>/`.

```text path=null start=null
fastlane/metadata/android/
└── en-US/
    ├── title.txt                 # App name (≤ 30 chars)
    ├── short_description.txt     # Short description (≤ 80 chars)
    ├── full_description.txt      # Full description (≤ 4000 chars)
    ├── video.txt                 # Optional YouTube URL
    ├── changelogs/               # Optional per-version code whatsnew
    │   └── 123.txt               # e.g., versionCode 123
    └── images/
        ├── icon.png              # 512x512 PNG (Play icon)
        ├── featureGraphic.png    # 1024x500 PNG/JPG
        ├── phoneScreenshots/     # 2–8 images (PNG/JPG)
        ├── sevenInchScreenshots/
        └── tenInchScreenshots/
```

Key files and constraints:

- title.txt: up to 30 chars
- short_description.txt: up to 80 chars
- full_description.txt: up to 4000 chars
- video.txt: a YouTube video URL (optional)
- changelogs/`<versionCode>`.txt: release notes for specific versionCode
- images/: PNG or JPG assets; Google Play validates dimensions and counts per device type

Sample files:

```text path=null start=null
# title.txt
My Example App
```

```text path=null start=null
# short_description.txt (≤ 80 chars)
Fast, private expense tracker with charts and encrypted backups.
```

```text path=null start=null
# full_description.txt (≤ 4000 chars)
Describe core value, features, privacy, and contact details.
```

Locales: create additional folders (e.g., `en-GB`, `de-DE`). Use Play-supported locale codes. Missing files fall back to your default listing in Play Console.

Screenshots: provide at least phone screenshots to pass validation. To speed up validation-only runs, you can skip uploading screenshots (see flags later).

### App Store (Deliver)

Common files per locale under `fastlane/metadata/<locale>/` (Apple).

```text path=null start=null
fastlane/metadata/
└── en-US/
    ├── description.txt           # Long description (≈ up to 4000 chars)
    ├── keywords.txt              # Comma-separated (≤ 100 chars total)
    ├── promotional_text.txt      # Optional (≤ 170 chars)
    ├── subtitle.txt              # Optional (≤ 30 chars)
    ├── marketing_url.txt         # Optional URL
    ├── privacy_url.txt           # Optional URL
    ├── support_url.txt           # Optional URL
    ├── release_notes.txt         # "What’s New" for latest version
    └── copyright.txt             # e.g., "© 2025 Your Company"
```

Notes:

- Apple field limits are enforced during `deliver`/review; avoid placeholders, profanity, competitor names.
- Screenshots for iOS can be managed via Deliver as well, but are out of scope here.

---

## Environment configuration

Create `fastlane/.env.fastlane` (do not commit secrets). Example:

```bash path=null start=null
# iOS / App Store Connect
IOS_APP_IDENTIFIER=com.example.app
APP_STORE_CONNECT_USERNAME=user@example.com
# Apple Developer Program team (Certificates/Profiles)
APP_STORE_TEAM_ID=YOUR_DEV_PORTAL_TEAM_ID
# App Store Connect team (selects the ASC workspace, avoids prompt)
FASTLANE_ITC_TEAM_ID=YOUR_ASC_TEAM_ID
FASTLANE_ITC_TEAM_NAME="Your ASC Team Name"

# Android / Google Play
ANDROID_APP_ID=com.example.app
GOOGLE_PLAY_JSON_KEY_PATH=/absolute/path/to/service-account.json
# Track: internal | alpha | beta | production
SUPPLY_TRACK=internal

# Optional (recommended for CI): ASC API key (non-interactive)
# ASC_KEY_ID=ABCDEFG123
# ASC_ISSUER_ID=00000000-0000-0000-0000-000000000000
# ASC_KEY_PATH=/absolute/path/to/AuthKey_ABCDEFG123.p8
```

Notes:

- Provide FASTLANE_ITC_TEAM_ID or FASTLANE_ITC_TEAM_NAME to avoid iOS team prompts.
- Keep JSON/P8 files out of VCS; reference absolute paths in CI.

---

## Appfile configuration

Use env-driven values; avoid hardcoding.

```ruby path=null start=null
# fastlane/Appfile (essentials)
app_identifier(ENV.fetch("IOS_APP_IDENTIFIER", "com.example.app"))
apple_id(ENV.fetch("APP_STORE_CONNECT_USERNAME", "user@example.com"))

# Apple Developer Portal team (Certificates, Identifiers & Profiles)
if ENV["APP_STORE_TEAM_ID"] || ENV["FASTLANE_TEAM_ID"]
  team_id(ENV["APP_STORE_TEAM_ID"] || ENV["FASTLANE_TEAM_ID"]) 
end

# App Store Connect team (to avoid team prompt)
if ENV["APP_STORE_ITC_TEAM_ID"] || ENV["FASTLANE_ITC_TEAM_ID"] || ENV["FASTLANE_ITC_TEAM_NAME"]
  itc_team_id(ENV["APP_STORE_ITC_TEAM_ID"] || ENV["FASTLANE_ITC_TEAM_ID"]) if (ENV["APP_STORE_ITC_TEAM_ID"] || ENV["FASTLANE_ITC_TEAM_ID"]) 
  itc_team_name(ENV["FASTLANE_ITC_TEAM_NAME"]) if ENV["FASTLANE_ITC_TEAM_NAME"]
end

# Optional: App Store Connect API key (preferred in CI)
if ENV["ASC_KEY_PATH"] && ENV["ASC_KEY_ID"] && ENV["ASC_ISSUER_ID"]
  app_store_connect_api_key(
    key_id: ENV["ASC_KEY_ID"],
    issuer_id: ENV["ASC_ISSUER_ID"],
    key_filepath: ENV["ASC_KEY_PATH"],
    duration: 1200,
    in_house: false
  )
end
```

---

## Ensure env loads before lanes

Fastlane’s dotenv may not load early enough for certain actions. Add a tiny helper and call it at lane start.

```ruby path=null start=null
# fastlane/Fastfile (helper)
def load_fastlane_env!
  base = File.expand_path(__dir__)
  candidates = [
    File.join(base, '.env.fastlane'),
    File.expand_path(File.join(base, '..', '.env.fastlane')),
    File.join(base, '.env'),
    File.expand_path(File.join(base, '..', '.env'))
  ]
  candidates.each do |p|
    next unless File.exist?(p)
    File.readlines(p, chomp: true).each do |line|
      line = line.strip
      next if line.empty? || line.start_with?('#')
      if line =~ /^([A-Za-z_][A-Za-z0-9_]*)=(.*)$/
        key = Regexp.last_match(1)
        val = Regexp.last_match(2).strip.gsub(/\A['"]|['"]\z/, '')
        if !ENV.key?(key) || ENV[key].to_s.strip.empty?
          ENV[key] = val
        end
      end
    end
  end
end
```

Call it in lanes:

```ruby path=null start=null
platform :ios do
  desc "Validate iOS metadata only"
  lane :validate_ios do
    load_fastlane_env!
    precheck
  end
end

platform :android do
  desc "Validate Play metadata/assets (no publish)"
  lane :validate_android do
    track = ENV.fetch('SUPPLY_TRACK', 'internal')
    pkg = ENV['SUPPLY_PACKAGE_NAME'] || ENV.fetch('ANDROID_APP_ID')

    # Resolve versionCode from track if not provided
    vc = (ENV['SUPPLY_VERSION_CODE'].to_i rescue 0)
    if vc <= 0
      codes = google_play_track_version_codes(
        json_key: ENV['GOOGLE_PLAY_JSON_KEY_PATH'],
        package_name: pkg,
        track: track
      )
      vc = codes.max if codes && codes.any?
    end

    supply(
      validate_only: true,
      json_key: ENV['GOOGLE_PLAY_JSON_KEY_PATH'],
      package_name: pkg,
      track: track,
      version_code: vc,
      skip_upload_changelogs: ENV['SUPPLY_SKIP_CHANGELOGS'] == '1'
    )
  end
end
```

Run:

- iOS: `fastlane ios validate_ios`
- Android: `fastlane android validate_android`

Skip Play screenshots/images during validation:

```bash path=null start=null
SUPPLY_SKIP_SCREENSHOTS=1 SUPPLY_SKIP_IMAGES=1 fastlane android validate_android
```

---

## Content rules and common validation failures

- Google Play short description must be ≤ 80 characters
  - Edit: `fastlane/metadata/android/en-US/short_description.txt`
- Avoid placeholders, profanity, competitor mentions, and future promises
- Fix broken links; ensure copyright year is current

Why Play uploads on validate?

- The Play API validates only after assets are uploaded to a draft edit. With `validate_only`, Fastlane uploads temporarily for checks and discards after.

---

## Troubleshooting

- iOS prompts for a team
  - Ensure `.env.fastlane` defines `FASTLANE_ITC_TEAM_ID` or `FASTLANE_ITC_TEAM_NAME`
  - Call `load_fastlane_env!` before `precheck`/`deliver`
- Google Play JSON key not found
  - Set `GOOGLE_PLAY_JSON_KEY_PATH` to an absolute path
- Short description too long
  - Trim to ≤ 80 chars and re-run validation

---

## CI tips

- Store JSON/P8 in CI secret storage; write to workspace paths at runtime
- Export env vars early in the job
- Prefer ASC API key to avoid 2FA/session prompts

---

## Quick reference

- iOS validate: `fastlane ios validate_ios`
- Android validate: `fastlane android validate_android`
- Skip Play screenshots: `SUPPLY_SKIP_SCREENSHOTS=1 SUPPLY_SKIP_IMAGES=1 fastlane android validate_android`
