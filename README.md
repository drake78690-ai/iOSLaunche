# iOS 18 Launcher for Android

A lightweight, Jetpack Compose-based iOS 18-style home screen launcher for Android.

## Features
- **Live app loading** via `LauncherApps` API (auto-updates on install/uninstall)
- **Authentic iOS 18 Squircle Icons** (`22.5%` continuous-curve radius, subtle inner specular highlight, notification badge dots)
- **Weather & Calendar Widgets** on the Home Screen
- **Paginated 4x6 Horizontal Home Screen Grid** (`HorizontalPager`)
- **Persistent Frosted-Glass Dock** (4 favorite apps)
- **Jiggle Mode** (long-press any icon or empty space to shake & uninstall apps)
- **Swipe-down Spotlight Search** (also accessible from the Search pill)
- **Categorized App Library** (rightmost page)
- **Edge-to-Edge & Predictive Back** support

## Tech Stack
- Kotlin 2.1
- Jetpack Compose & Material 3
- Android `LauncherApps` API

## Build & Install
1. Open this folder in **Android Studio** (or push to GitHub and build via GitHub Actions).
2. Sync Gradle and run on an Android device (API 26+).
3. Press the **Home** button and select **iOS Launcher** as your default Home app.
