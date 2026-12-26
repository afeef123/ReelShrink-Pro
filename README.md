<div align="center">

# ReelShrink Pro

**Compress videos for Reels, Shorts, WhatsApp, and everyday sharing.**

Batch video compression · Target file size · Android preview

[![Download Android preview APK](https://img.shields.io/badge/Download_APK-Android_Preview-087D83?style=for-the-badge&logo=android&logoColor=white)](https://github.com/afeef123/ReelShrink-Pro/releases/download/android-preview/ReelShrink-Pro.apk)

[Release notes](https://github.com/afeef123/ReelShrink-Pro/releases/tag/android-preview) · [Report a bug](https://github.com/afeef123/ReelShrink-Pro/issues/new)

</div>

For a quick export, choose a sharing preset. For a strict upload limit, set a target size and compare the result with the original before sharing.

## Screenshot

<img src="./reelshrink-pro-ui.png" width="360" alt="ReelShrink Pro mobile interface showing the video picker and compression presets">

## Features

- **Batch compression** for multiple videos in a queue.
- **Presets** for Instagram Reels, Stories and Feed, YouTube Shorts, WhatsApp, and camera clips.
- **Custom export settings** for bitrate or target file size, resolution, and frame rate.
- **Trim and compare** with a clip trimmer and split or side-by-side previews.

## Android installation

Download `ReelShrink-Pro.apk` from the preview release and open it on your Android device. This published APK is a debug build. To try a newer CI build, open a successful run under Recent CI builds and download its `ReelShrink-Pro-APK` artifact. GitHub may require sign-in to download artifacts.

## Build from source

Extract [`ReelShrink-Pro-Android.zip`](./ReelShrink-Pro-Android.zip), then run the following from the extracted project using JDK 21, Gradle 8.5, and the Android SDK, matching the CI environment.

```sh
cd reelshrink-pro-android
gradle assembleDebug
```

The APK is created at `app/build/outputs/apk/debug/app-debug.apk`. The [GitHub Actions workflow](https://github.com/afeef123/ReelShrink-Pro/actions/workflows/build-apk.yml) builds a debug APK when release signing is unavailable.

---

[More apps by Muhammed Afeef](https://github.com/afeef123) · [Report an issue](https://github.com/afeef123/ReelShrink-Pro/issues)
