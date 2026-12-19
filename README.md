# CubeTac
Native Android custom Canvas 3D cube (orthographic projection). No external game libraries.

## GitHub build
Create a repository, extract this ZIP, and upload all contents including `.github/workflows/build.yml` to its root (not an enclosing folder). GitHub Actions must be enabled. Open Actions > Build Android APK > Run workflow, or push to main/master. After success download the CubeTac-APK artifact and extract app-debug.apk.

## Install
Enable Developer options and USB debugging, connect phone, accept authorization, then run `adb devices` and `adb install -r app-debug.apk` from Android platform-tools. Debug APK is signed automatically by Gradle. Different build machines may use different debug signing keys; uninstall old app if signature mismatch (deletes app data).

## Rules
26 physical pieces, shared marks across stickers, no overwriting. A face is won by an exclusive three-in-a-row; if both players have a line the face is neutral. Classic first-face stops immediately; most-faces stops after 26 moves. Shuffle mode uses legal random outer-layer quarter turns, then restores original positions and sticker orientations after 26 moves, keeping marks on pieces. Since evaluation is deferred until sorting, both win settings use most-faces scoring in shuffle mode. Easy bot random, medium heuristic, hard two-ply heuristic; not unbeatable. Map selects a face; swipe cube to rotate. Settings apply on New game. No persistence across app restart. 

## Local build
JDK 17, Gradle 8.9, Android SDK 35: `gradle :app:assembleDebug`.
Source provided; Android compilation/device testing not performed in authoring environment.
