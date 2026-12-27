# deploy-hub-workflows

Central GitHub Actions Reusable Workflows for **DeployHub** mobile app deployments (Flutter Android/iOS & native Android).

## Workflows
- `.github/workflows/reusable-deploy-mobile.yml`: Flutter Android (`.aab` → Google Play) + iOS (`.ipa` → TestFlight, `runs-on: xcode-27`)
- `.github/workflows/reusable-android-native.yml`: Native Android Gradle (`.aab` → Google Play)
- `templates/caller-deploy-mobile.yml`: Thin caller workflow template placed in each target repository at `.github/workflows/deploy-mobile.yml`
- `fastlane/Fastfile`: Starter Fastlane lanes (`supply` / `deliver` / `upload_to_testflight`)

> Contains zero secrets. All signing certificates and API keys are supplied exclusively via repository GitHub Actions Secrets.
