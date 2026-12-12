# Revival Roadmap

This fork revives [arunk140/nth-kbd](https://github.com/arunk140/nth-kbd)
(last upstream release: v0.0.8, November 2024). Work happens in small,
build-verified batches — nothing ships that CI has not compiled and that
has not been tested on a real device.

## Batch 1 — Identity + build proof (this batch)

- [x] README with a prominent modified-fork notice and full credit
- [x] GitHub Actions workflow that builds a debug APK (`assembleStableDebug`)
- [ ] First green CI build on this fork
- [ ] Install the CI APK on a real phone and smoke-test typing, themes,
      translation panel, and voice input

## Batch 2 — Toolchain and SDK update

- [ ] Gradle / Android Gradle Plugin / Kotlin updates (from Gradle 8.2,
      AGP 8.2.0, Kotlin 1.9.20)
- [ ] compileSdk/targetSdk from 34 to a current Android version
- [ ] Dependency updates (Compose BOM, AndroidX, OkHttp, ACRA)
- [ ] Fix whatever the Batch 1 CI build surfaces

## Batch 3 — Upstream FUTO merge

- [ ] Diff this fork against the FUTO version it was based on, and list
      every local change (Nothing themes, translation panel, ASCII
      emoticons, font, glyph SDK)
- [ ] Re-apply those changes on top of current FUTO Keyboard instead of
      merging two years of drift blindly
- [ ] Re-test Arabic/RTL typing and dictionaries after the merge

## Decisions still open

- **Package name / signing:** the app currently uses
  `com.arunk140.inputmethod.latin`. A fork cannot update over the original
  install (different signing key), so a new applicationId is likely —
  meaning this fork installs side-by-side with the original.
- **Release channel:** GitHub Releases first; F-Droid is unlikely because
  of the non-commercial license.

## License guardrails (FUTO Source First 1.0-kb)

- Free of charge, non-commercial distribution only
- Keep license/copyright notices and FUTO payment functionality intact
- Clearly mark modified copies (done in the README)
