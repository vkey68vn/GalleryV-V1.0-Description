# GalleryV — Gallery V1.0

**By Vkey68vn**

An independent, ad-free Android photo gallery and video player inspired by iPadOS, designed primarily for the entire Lenovo Legion Y700 tablet series and compact Android tablets with displays smaller than 10 inches. No root or bootloader unlock required.

[Download latest release](https://github.com/vkey68vn/GalleryV-V1.8-Description/releases/latest)

## Highlights

### Photo library

- iPadOS-inspired interface with a Liquid Glass banner, original multicolored flower icon, and light and dark themes.
- Adaptive sidebar for portrait and landscape orientations, with pinch-to-resize photo grids.
- Automatic library updates through Android MediaStore.
- Browse folders, albums, favorites, recent photos, videos, screenshots, screen recordings, RAW images and animated images.
- Offline People (Portraits) category using ML Kit pose and face detection, with cached recognition results.
- Multi-selection, sharing, favorites, hiding and trash management.
- Full-screen photo viewer with pinch-to-zoom, double-tap zoom, swipe navigation and swipe-to-dismiss gestures.
- Photo and video metadata viewer.

### Video player

- AndroidX Media3 / ExoPlayer playback, including opening local videos from compatible file managers.
- Manual playback without autoplay when opening a new video.
- Play/Pause automatically hides after five seconds; its touch area remains active while unlocked.
- Horizontal swipe to seek and double-tap either side to skip backward or forward by five seconds.
- Vertical swipe on the lower left to adjust brightness and on the lower right to adjust volume.
- Minimal brightness and volume indicators with sun or speaker icons and percentage values.
- Playback lock with automatic five-second button hiding. Tap anywhere to reveal the unlock button, then tap it to unlock.
- Video control gestures disabled while locked.
- Keep the screen awake during playback, pinch-to-zoom and screen rotation.

### Privacy and file management

- Password-protected Hidden album within GalleryV (app-level hiding, not file encryption).
- Recently Deleted collection with restore and permanent deletion actions.
- Share through installed applications, save copies to Files, copy media URIs and set wallpapers with crop, rotation and preview controls.

### PhotoDrop — wireless media transfer

- Send and receive photos and videos between Android and iPhone/iPad over the same Wi-Fi network using a browser and QR code.
- Open PhotoDrop from the sidebar to receive, or select media and choose Share → PhotoDrop to send.
- Scan the QR code, keep the session open and enable receiving when prompted.
- Optional sharing through LocalSend when installed separately.
- Use a trusted local network for transfers; PhotoDrop uses local HTTP.

### Google Drive backup and restore

- Connect your Google account and authorize GalleryV to access its Drive files.
- Back up original-quality photos and videos to `GalleryV Backup`, preserving folder paths when available.
- SHA-256 content checks help prevent duplicate backups and restores.
- Manual and scheduled background backups, with Wi-Fi and charging preferences.
- Hidden and Recently Deleted items are excluded from backup.
- Restore through Sidebar → Cloud Backup → connect the same Google account → Restore, review and confirm.
- Requires internet access, compatible Google Play services and an authorized Google account.

## Android compatibility

| Item | Details |
| --- | --- |
| Minimum Android version | Android 11 (API 30) |
| Android versions | Android 11, 12, 12L, 13, 14 and newer compatible versions |
| Target / Compile SDK | 34 / 35 |
| Priority devices | All generations of Lenovo Legion Y700 tablets and Android tablets under 10 inches |
| Display orientation | Portrait and landscape |
| Languages | Vietnamese and English, with fallback for other system languages |
| Root / bootloader unlock | Not required |
| Package name | `com.galleryxios.photos` |
| Source version | 1.0.5 (versionCode 44) |

The Lenovo Legion Y700 Gen 4 is the primary tested device. Other Y700 generations and compact tablets are priority design targets, not individually verified devices. For high-refresh-rate displays, select the desired refresh rate in system settings. Smooth sidebar animations have been confirmed at 165 Hz on the Y700 Gen 4.

## Installation

1. Download `GalleryV.apk` from [GitHub Releases](https://github.com/vkey68vn/GalleryV-V1.8-Description/releases).
2. Allow installation from the source application if Android prompts you.
3. Install and open GalleryV (Ảnh in Vietnamese), then allow access to photos and videos.

### Install with ADB (Windows)

Download [Android SDK Platform-Tools](https://developer.android.com/tools/releases/platform-tools), extract it, enable Developer options and USB debugging, connect the device and approve the RSA authorization prompt. Open Command Prompt in the platform-tools directory:

```cmd
adb devices
adb shell getprop ro.build.version.sdk
adb install -r "C:\path\to\GalleryV.apk"
```

Replace the example path with the actual APK path. For wireless debugging, use the pairing and connection addresses displayed on the device:

```cmd
adb pair IP:PAIR_PORT
adb connect IP:ADB_PORT
adb devices
```

## Grant permissions using ADB (optional)

Run the commands appropriate for your Android version after installing GalleryV, on a device you own or are authorized to manage. Root is not required.

### Android 11–12L (API 30–32)

```cmd
adb shell pm grant com.galleryxios.photos android.permission.READ_EXTERNAL_STORAGE
```

### Android 13 and newer (API 33+)

```cmd
adb shell pm grant com.galleryxios.photos android.permission.READ_MEDIA_IMAGES
adb shell pm grant com.galleryxios.photos android.permission.READ_MEDIA_VIDEO
```

On Android 14 and newer, select full photo and video access in Settings → Apps → GalleryV → Permissions if necessary.

### Allow in-app APK updates

Enable **Allow from this source** when prompted by Android. Alternatively, on compatible ROMs:

```cmd
adb shell appops set com.galleryxios.photos REQUEST_INSTALL_PACKAGES allow
```

Android may still require installation confirmation.

### Delete, restore and Google Drive confirmation dialogs

Confirm MediaStore deletion, trash and restore requests on screen. GalleryV does not declare `MANAGE_MEDIA` or `MANAGE_EXTERNAL_STORAGE`; granting these is not a supported way to remove those dialogs. Google sign-in and Drive OAuth consent must also be completed interactively.

Internet, network state, audio adjustment and wallpaper permissions are declared as normal permissions. Video brightness is adjusted at window level; `WRITE_SETTINGS` is not required.

### Verify permissions and restart GalleryV

```cmd
adb shell dumpsys package com.galleryxios.photos
adb shell am force-stop com.galleryxios.photos
adb shell monkey -p com.galleryxios.photos -c android.intent.category.LAUNCHER 1
```

## Software updates

Open GalleryV → Settings → Software Update → Check for Updates. The app checks GitHub Releases for a newer versionCode and validates the update package before launching the Android installer. Releases must contain `GalleryV.apk` and `update.json`.

Install updates with the same package name and signing certificate to preserve application data. Do not uninstall the existing app just to update it.

## Build from source

Built with Kotlin, Jetpack Compose, Media3, Coil, ML Kit, WorkManager, NanoHTTPD, ZXing and Google Play services Auth.

Requirements: JDK 17, Gradle 8.9, Android SDK 35 and Build Tools 35.0.0.

Extract `GalleryV_V1.0.5_Source.zip` and open the project in Android Studio, or run:

```sh
gradle :app:assembleDebug
```

Output: `app/build/outputs/apk/debug/app-debug.apk`.

The official workflow uses a private signing key and verifies the release signature. Independent builds require their own signing configuration. Never publish signing keys or passwords. The project owner can run GitHub Actions with `publish_update=false` for testing or `true` to publish a tested release.

## About

**Gallery V1.0 — By Vkey68vn**  
Last build: DD/MM/YYYY (automatically generated at build time in Vietnam time).

Developer: [Vkey68vn](https://github.com/vkey68vn)

GalleryV is an independent project inspired by iPadOS and is not affiliated with Apple, Google or Lenovo. Third-party libraries and assets remain subject to their respective licenses. Public access to the repository does not itself grant a license to reuse its source code.
