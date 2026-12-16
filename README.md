# ReelShrink Pro

**Compress videos for Reels, Shorts, WhatsApp, and everyday sharing.**

[**Download the Android APK**](https://github.com/afeef123/ReelShrink-Pro/releases/download/android-preview/ReelShrink-Pro.apk) · [Release notes](https://github.com/afeef123/ReelShrink-Pro/releases/tag/android-preview)

ReelShrink Pro is an Android video compressor with batch processing, clip trimming, and presets for social posts and camera footage. Pick a preset or tune the bitrate, target file size, resolution, and frame rate.

## App screenshot

<img src="./reelshrink-pro-ui.png" width="360" alt="ReelShrink Pro mobile interface showing the video picker and compression presets">

## Features

- **Batch compression** for multiple videos in a queue.
- **Presets** for Instagram Reels, Stories and Feed, YouTube Shorts, WhatsApp, and camera clips.
- **Custom export settings** for bitrate or target file size, resolution, and frame rate.
- **Trim and compare** with a clip trimmer and split or side-by-side previews.

## Android installation

Download `ReelShrink-Pro.apk` from the link above and open it on your Android device. The APK is a debug build published as a preview.

## Build from source

Extract [`ReelShrink-Pro-Android.zip`](./ReelShrink-Pro-Android.zip), then run the following from the extracted project using Java 17, Gradle 8.5, and the Android SDK.

```sh
cd reelshrink-pro-android
gradle assembleDebug
```

The APK is created at `app/build/outputs/apk/debug/app-debug.apk`. The [GitHub Actions workflow](https://github.com/afeef123/ReelShrink-Pro/actions/workflows/build-apk.yml) runs the same build.
