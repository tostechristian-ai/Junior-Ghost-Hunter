# Junior Ghost Hunter

A spooky pixel-art paranormal investigation game that runs directly in your browser. Explore 12 haunted stages, scan for EMF anomalies, and collect evidence.

Junior Ghost Hunter my spooky browser game where you investigate dark anomalies, track with an EMF detector, and manage a flashlight battery that drains as you push through each level.
​Aim your flashlight to turn, walk and clamp along the edges with A/D or the arrow keys, or touch screen grab double-AA battery pickups when juice gets low, and watch out for what lurks in the dark. Works on desktop and mobile.
​Looking for playtesters! Try it out and tell me what feels smooth, what feels tense, and what breaks.

## Play

Open [the GitHub Pages version](https://tostechristian-ai.github.io/junior-ghost-hunter/) in a modern browser. No installation or build step is required.

## Controls

- **Menus:** Use the arrow keys and Enter/Space, or click/tap menu options.
- **Move:** Left/Right arrows or **A/D**. On touch screens, use the on-screen movement controls.
- **Scan:** Press and hold **Space**, or tap/hold the EMF panel when a signal reaches the target zone.
- **Investigate:** Click/tap the room to use the flashlight and inspect anomalies.
- **Pause:** Use the on-screen pause control.

The title menu includes **How to Play** with the full field guide. Game progress and settings are saved in your browser.

## Run locally

Open `index.html` in a modern browser. The game is a single self-contained HTML file; there are no dependencies or build tools.

## Android APK

The Android app wraps the game in a fullscreen WebView and bundles the current `index.html` as an offline asset. A JDK 17, Android SDK (API 35), and Gradle 8.9 are required to build locally:

```powershell
cd android
gradle copyNamedDebugApk
```

The installable debug APK is written to `android/app/build/outputs/apk/debug/Junior Ghost Hunter.apk`. The Android Gradle build copies the repository's `index.html` and `ghost hunter junior.png` into the app before packaging, so the website and artwork remain the source of truth.

GitHub Actions builds this APK for pushes, pull requests, and manual runs. Download it from the run's **Artifacts** section. Pushing a version tag such as `v1.0.1` also publishes the APK as a GitHub Release asset. Debug APKs are suitable for testing; publishing a store-ready signed APK requires configuring a release signing key.
