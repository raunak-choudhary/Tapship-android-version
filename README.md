# Tapship Android

The Android client for **Tapship**, a farmer to customer e-mandi platform that connects growers, buyers, and transport drivers in a single marketplace.

## Overview

Tapship began as a web platform aimed at removing intermediaries from Indian agricultural trade. The people it was built for, however, are far more likely to own a phone than a desktop computer, so reaching them meant shipping something installable.

This app is that delivery vehicle. Rather than rebuilding every screen natively, it wraps the deployed Tapship web platform in a native Android shell, so the marketplace arrives as an installable app with a launcher icon while the web codebase stays the single source of truth for features and business logic.

That decision is the interesting part of the project. It trades native polish for a guarantee that the phone and the browser never disagree about how bidding, listings, or transport matching behave.

## What It Does

- Loads the Tapship platform inside a full-screen WebView with JavaScript enabled
- Shows a progress indicator and a waiting message while a page loads
- Detects load failures and swaps in a dedicated offline screen instead of a browser error, with tap to retry
- Supports file selection for uploads, with separate handling paths for Android 4.1, Android 5.0 and above, and older devices
- Maps the hardware back button to WebView history, so back navigates within the marketplace rather than closing the app
- Runs locked to portrait with the action bar hidden, so the web content occupies the whole screen
- Ships a custom launcher icon in adaptive form across every screen density

## Architecture

A deliberately thin single-activity application.

```
app/src/main/
  java/com/example/tapship/
    MainActivity.java          Single activity, hosts the WebView and all its clients
  res/
    layout/activity_main.xml   WebView, progress bar, loading text, offline image
    drawable/                  Logo and offline graphic
    mipmap-*/                  Adaptive launcher icons, all densities
    values/                    Colors, strings, themes
  AndroidManifest.xml
```

`MainActivity` builds the whole experience:

**WebView setup** enables JavaScript and points the view at the deployed platform URL.

**A WebChromeClient** handles page load progress and file chooser requests, implementing the three different chooser signatures Android has used across versions so uploads work on older and newer devices alike.

**A WebViewClient** handles navigation and error states. On a load error it stops loading, steps back in history if possible, hides the web view, and shows a full-screen offline graphic that relaunches the activity when tapped.

**Key handling** intercepts the back button so it walks WebView history first and only exits once there is nowhere left to go back to.

## Tech Stack

- Java 8
- Android SDK, compile and target API 30 (Android 11), minimum API 29 (Android 10)
- Android WebView with `WebViewClient` and `WebChromeClient`
- AndroidX AppCompat 1.1.0
- Material Components 1.1.0
- ConstraintLayout 1.1.3
- Gradle 6.5 with the Android Gradle plugin
- JUnit and Espresso scaffolding from the Android Studio template

**Permissions requested:** Internet, network state, and external storage read and write.

## Building

Requires Android Studio, or a local Android SDK with API level 30 installed.

**In Android Studio**

Open the project directory and let Gradle sync, then run on a device or emulator running Android 10 or newer.

**From the command line**

```bash
./gradlew assembleDebug
```

The APK is written to `app/build/outputs/apk/debug/`.

To install directly on a connected device:

```bash
./gradlew installDebug
```

Note that `minSdkVersion` is 29, so the app will not install on devices below Android 10.

## A Note on the Backend

The app points at the Tapship web platform's hosted deployment. That deployment was on a free hosting tier from the project's original 2021 timeframe and should not be assumed to still be serving. To run the client against a working backend, host the [Tapship web platform](https://github.com/raunak-choudhary/Tapship_Undergrad_Final_Project) and update the URL constant in `MainActivity`.

## Related Repository

- [Tapship web platform](https://github.com/raunak-choudhary/Tapship_Undergrad_Final_Project), the PHP, Python, and MySQL application this client displays, including the farmer, customer, and driver dashboards, the bidding workflow, and the distance-based matching logic

## Team

Built as a final year Bachelor of Engineering project in Computer Science and Engineering at Shri Madhwa Vadiraja Institute of Technology and Management, Bantakal, affiliated to Visvesvaraya Technological University.

- Raunak Choudhary
- Ashutosh Kumar
- Faheem Ahmad
- Ganpat Patel
