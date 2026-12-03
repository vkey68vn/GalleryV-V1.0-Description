# V1.7.2 — Package migration

Android applicationId and namespace, Kotlin packages, Gradle project name and recommended GitHub repository name: `com.galleryxios.photos`. Launcher names unchanged (Ảnh / GalleryV). New application ID installs separately from the old app; app-private data does not migrate automatically. Build not tested.

# V1.7.1 — Localized launcher name

Vietnamese: Ảnh. English and fallback: GalleryV. Package unchanged. Artifact: GalleryV-V1.7.1-APK. No APK build or device test performed.

# Photos 1.0 — Android source prototype
Open this folder in Android Studio (JDK 17, Android SDK 35, Gradle 8.9). Sync Gradle, then Build > Build APK(s). No wrapper is bundled; use Android Studio's local Gradle 8.9 or run `gradle wrapper --gradle-version 8.9` with an installed Gradle. APK: app/build/outputs/apk/debug/app-debug.apk. Install with adb install -r app-debug.apk.

Features: local MediaStore gallery, month groups, album collections, name/album search, adaptive grid, system dark theme, swipe viewer, pinch zoom, video playback, favorites, local hidden list, share and Android trash confirmation. Hidden items are only hidden inside this app, not secured. No internet permission. No editing, face recognition, custom albums, trash browsing/restoration or biometric lock yet. Refresh manually after external media changes. This is an uncompiled prototype; Android SDK/Gradle unavailable in the creation environment. Test permissions, video, rotation and deletion on device before relying on it.

## 1.1 — Đã xóa gần đây
Mở Bộ sưu tập > Đã xóa gần đây. MediaStore truy vấn mục IS_TRASHED, dùng DATE_EXPIRES để hiển thị thời hạn thực tế. Khôi phục và xóa vĩnh viễn từng mục hoặc hàng loạt qua hộp thoại xác nhận Android. Không khôi phục file đã xóa vĩnh viễn hoặc thùng rác riêng của ứng dụng khác. Cần quyền đọc đầy đủ ảnh/video. Chưa kiểm thử build hoặc thiết bị; giao diện mô phỏng iOS, chưa có khóa sinh trắc học.

## V1.2 (prototype, not compiled)
Media3 custom player: play/pause, mute, looping, filmstrip, seeking, auto-hide. Photo editor: brightness, saturation, reset, save PNG copy; bundled ML Kit selfie segmentation for person background removal. Images capped at 4096 pixels on longest side. Original preserved. No object removal, generative fill, video trimming, pinch zoom video or shared transitions yet. Android SDK/Gradle build and device testing required. UI is inspired by iOS, not pixel-identical.

## V1.3 — bản thử nghiệm offline
- Giữ nguyên mã nguồn V1.2, package và trình phát Media3.
- ML Kit selfie segmentation: tách nền người, thêm xóa phông người bằng mask và nền làm mờ.
- Tăng nét unsharp, khử nhiễu bilateral 3x3, cân màu gray-world, mở rộng viền bằng kéo dài pixel: thuật toán truyền thống, KHÔNG phải AI tạo sinh.
- Chưa có model LaMa, Real-ESRGAN, GFPGAN, sky segmentation hoặc outpainting. Xóa vật thể, phục hồi mặt, thay trời và mở rộng tạo sinh chưa triển khai. Không có model giả hoặc nút giả.
- Không yêu cầu Internet lúc xử lý; Gradle cần tải dependencies khi build lần đầu. Không có SDK/Gradle trong môi trường tạo dự án nên chưa build/test. Ảnh giới hạn 4096 cạnh dài khi đọc, mở rộng viền có thể tăng kích thước; lưu bản sao PNG.

## V1.4 — Share sheet
Custom Compose share sheet, multi-selection, Android chooser, direct installed app shortcuts, single-file export and content URI clipboard. GPS stripping and actual AirDrop are not implemented. Existing V1.3 AI limitations remain. Not compiled or device tested.

## GitHub Actions
Upload repository contents including `.github/workflows/build.yml` to main. Actions → Build com.galleryxios.photos APK → Run workflow. Download GalleryV-V1.7.2-APK artifact and extract app-debug.apk. Debug signing may differ between runners; do not uninstall an existing app without backing up app-local data. Use a persistent signing key for future releases.

## V1.5 PhotoDrop
- Safari: mở PhotoDrop từ thư viện để nhận, hoặc từ bảng chia sẻ để gửi. Cùng Wi-Fi, quét QR, giữ hộp thoại mở. Bật cho phép nhận trước khi tải lên. Tệp nhận lưu Pictures/PhotoDrop hoặc Movies/PhotoDrop; đóng hộp thoại nhận để làm mới thư viện.
- LocalSend: chuyển tệp sang ứng dụng LocalSend cài riêng trên cả hai máy; không phải triển khai giao thức native. https://localsend.org/
- HTTP LAN không mã hóa; chỉ dùng mạng tin cậy. URL ngẫu nhiên theo phiên, không chia sẻ URL với người lạ. Safari có thể chuyển đổi định dạng khi chọn từ Photos; chọn tệp gốc từ Files nếu cần.
- Chưa build hoặc kiểm thử thiết bị. Không có AirDrop, lịch sử, xác nhận từng tệp hoặc tốc độ MB/s. Giới hạn nhận 8 GiB/tệp; không hỗ trợ resume.

## V1.6 — Wallpaper
Share one still image → Đặt hình nền. Crop preview, pinch/pan, sliders, 90-degree rotation, reset, portrait/landscape 10:16, home/lock/both via WallpaperManager. Input decoded to at most 4096 px on longest edge; original unchanged. Launcher may apply additional cropping. No live wallpaper. Build artifact Photos-V1.6-APK. Not compiled or device tested.

## V1.7
Android system locale resources: English (default), Vietnamese. Other languages fall back to English. Safari page remains English. Not compiled or device tested.

## 1.7.3
Original translucent floral adaptive launcher icon inspired by iOS; not an exact Apple asset. Build not tested.
