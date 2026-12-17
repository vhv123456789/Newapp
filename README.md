# CodeLockScreen (Android - GitHub Actions Ready)

Dự án đã được bổ sung đầy đủ file cấu hình Gradle (`settings.gradle.kts`, `build.gradle.kts`, `app/build.gradle.kts`, `gradle.properties`) và workflow GitHub Actions (`.github/workflows/build-apk.yml`) để tự động build ra file `.apk` trên máy chủ GitHub.

## Cách build ra file APK bằng GitHub Actions
1. Tạo một repository mới trên **GitHub**.
2. Giải nén file ZIP này và tải toàn bộ các file/thư mục bên trong `CodeLockScreen/` lên gốc repository đó (bao gồm cả thư mục `.github/workflows/build-apk.yml`).
3. Vào tab **Actions** trên GitHub -> chọn **Build Android APK** -> bấm **Run workflow**.
4. Chờ 2-4 phút cho đến khi hiện dấu tick xanh -> mở lần chạy đó -> tải mục **Artifacts (`CodeLockScreen-apk`)**.
5. Giải nén file tải về để lấy `app-debug.apk` và cài lên điện thoại Android.

## Mật khẩu mở khóa mặc định
- `1234` (có thể đổi trực tiếp trong ứng dụng).
