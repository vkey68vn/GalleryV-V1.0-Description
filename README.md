# GalleryV — Gallery V1.0

**By Vkey68vn**

An independent, ad-free Android photo gallery and video player inspired by iPadOS, designed primarily for the entire Lenovo Legion Y700 tablet series and compact Android tablets with displays smaller than 10 inches. No root or bootloader unlock required.

[Download latest release](https://github.com/vkey68vn/GalleryV-V1.8-Description/releases/latest)

## Screenshots

Actual GalleryV screenshots in portrait and landscape orientations (Vietnamese interface).

### Landscape library

<img src="screenshots/library-landscape.png" width="100%" alt="Landscape photo library and sidebar">

### Portrait library and collections

<p align="center">
  <img src="screenshots/library-portrait.png" width="48%" alt="Portrait photo library">
  <img src="screenshots/sidebar-portrait.png" width="48%" alt="Portrait sidebar and People category">
</p>

### Video player

<img src="screenshots/video-landscape.png" width="100%" alt="Landscape video player">

<p align="center">
  <img src="screenshots/video-portrait.png" width="48%" alt="Portrait video player">
</p>

### Cloud backup and PhotoDrop

<p align="center">
  <img src="screenshots/cloud-backup.png" width="48%" alt="Google Drive backup settings">
  <img src="screenshots/photodrop.png" width="48%" alt="PhotoDrop wireless transfer">
</p>

## Highlights

- **100% ad-free — no advertisements.**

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
| Android versions | Android 11, 12, 12L, 13, 14, 15, 16 and 17 (API 30–37) |
| Target / Compile SDK | 34 / 35 |
| Priority devices | All generations of Lenovo Legion Y700 tablets and Android tablets under 10 inches |
| Display orientation | Portrait and landscape |
| Languages | Vietnamese and English, with fallback for other system languages |
| Root / bootloader unlock | Not required |
| Package name | `com.galleryxios.photos` |
| Source version | 1.0.5 (versionCode 44) |

For high-refresh-rate displays, select the desired refresh rate in system settings.

## Installation

1. Download `GalleryV.apk` from [GitHub Releases](https://github.com/vkey68vn/GalleryV-V1.8-Description/releases).
2. Allow installation from the source application if Android prompts you.
3. Install and open GalleryV (Ảnh in Vietnamese), then allow access to photos and videos.

## Advanced ADB permissions (optional)

To reduce Android system confirmation popups when deleting photos or videos, moving media to Recently Deleted, or restoring media from the trash, connect your device with USB or wireless debugging enabled. Open Command Prompt in the [Android SDK Platform-Tools](https://developer.android.com/tools/releases/platform-tools) directory and run:

```cmd
adb shell appops set com.galleryxios.photos WRITE_MEDIA_IMAGES allow
adb shell appops set com.galleryxios.photos WRITE_MEDIA_VIDEO allow
```

These optional AppOps overrides are ROM-dependent and may not suppress MediaStore confirmation dialogs on every Android version. If Android still displays a confirmation, approve it on screen. GalleryV V1.0.5 does not declare `MANAGE_MEDIA`; silent deletion and trash operations are not guaranteed. No root is required.

## Software updates

Open GalleryV → Settings → Software Update → Check for Updates. The app checks GitHub Releases for a newer versionCode and validates the update package before launching the Android installer. Releases must contain `GalleryV.apk` and `update.json`.

Install updates with the same package name and signing certificate to preserve application data. Do not uninstall the existing app just to update it.

## About

**Gallery V1.0 — By Vkey68vn**  
Last build: DD/MM/YYYY (automatically generated at build time in Vietnam time).

Developer: [Vkey68vn](https://github.com/vkey68vn)

GalleryV is an independent project inspired by iPadOS and is not affiliated with Apple, Google or Lenovo. Third-party libraries and assets remain subject to their respective licenses. Public access to the repository does not itself grant a license to reuse its source code.
