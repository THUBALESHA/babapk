# BABA Android app

This repository contains the complete Android Studio project for **BABA** and a
GitHub Actions workflow that automatically builds a debug APK.

The app is a native Android WebView shell for the hosted BuyLocal website:
**https://buylocal.gt.tc/**

> This is not an offline copy of the website. The PHP application and MySQL
> database must remain deployed on a PHP/MySQL hosting provider. The Android
> app needs an internet connection to load the website, sign-in, listings and
> checkout pages.

## Build automatically with GitHub

1. Create a new GitHub repository (for example, `baba-android`).
2. Upload the **contents of this project folder** to the repository root.
   Do not upload the original nested ZIP files.
3. Make sure the default branch is `main` or `master`.
4. Open the repository's **Actions** tab and enable GitHub Actions if prompted.
5. Push a commit to `main`/`master`, open a pull request, or run
   **BABA Android CI** manually using **Actions → BABA Android CI → Run workflow**.
6. When the workflow succeeds, open the run and download the
   **BABA-Android-APK** artifact.
7. Extract the downloaded artifact ZIP. Install `BABA-debug.apk` on an Android
   device. If prompted, allow the browser or Files app to install unknown apps.

The APK is generated at:
`app/build/outputs/apk/debug/app-debug.apk`

The workflow also uploads a SHA-256 checksum file alongside the APK.

## Build locally

Requirements:
- Android Studio with Android SDK Platform 35 and Build Tools 35.0.0
- JDK 17
- Gradle 8.9

From the project root, run:

```bash
gradle clean assembleDebug
```

Then find the APK at
`app/build/outputs/apk/debug/app-debug.apk`.

## Android project configuration

- Application ID / namespace: `za.co.thubalesha.baba`
- App label: `BABA`
- Minimum Android version: API 23 (Android 6.0)
- Compile SDK: 35
- Target SDK: 35
- Android Gradle Plugin: 8.7.3
- Gradle: 8.9
- Java: 17

## Workflow file

The new workflow is:
`.github/workflows/android-ci.yml`

It builds from the Android project at the repository root. It does **not**
use or depend on the old `build-apk.yml` workflow or the previous nested
source-archive extraction process.

## Troubleshooting

If a GitHub build fails, open the failed run, select the failed job, and share
the first meaningful error from the build log. Do not share passwords,
signing keys, access tokens, or other secrets.

## Release note

This workflow creates a debug APK for testing and direct installation. A
Play Store release requires a separately configured signed release build and
secure signing credentials.
