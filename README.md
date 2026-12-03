# TÀI LIỆU KỸ THUẬT DỰ ÁN GLOWIE (MỤC 1 – 10)
## 1. Project Overview

### 1.1. Giới thiệu dự án

**GLOWIE** là nền tảng Marketplace trên thiết bị di động, được phát triển nhằm kết nối khách hàng với các nhà cung cấp dịch vụ làm đẹp và chăm sóc cá nhân như salon tóc, tiệm nail, spa và các cơ sở chăm sóc sắc đẹp.

Ứng dụng cho phép khách hàng tìm kiếm cửa hàng, xem thông tin dịch vụ, tham khảo giá cả, lựa chọn khung giờ phù hợp và thực hiện đặt lịch trực tuyến. Đồng thời, các nhà cung cấp dịch vụ có thể quản lý thông tin cửa hàng, dịch vụ, lịch làm việc và các yêu cầu đặt lịch thông qua hệ thống.

### 1.2. Mục tiêu ứng dụng

- **Đối với Customer:** Hỗ trợ tìm kiếm dịch vụ, khám phá cửa hàng, đặt lịch, thanh toán và theo dõi trạng thái booking.
- **Đối với Merchant:** Hỗ trợ quản lý cửa hàng, dịch vụ, lịch làm việc, khung giờ và đơn đặt lịch.
- **Đối với Admin:** Hỗ trợ quản lý người dùng, cửa hàng, hoạt động và dữ liệu của nền tảng.

### 1.3. Các phân hệ chính

| Phân hệ | Chức năng chính |
|---------|-----------------|
| Customer | Tìm kiếm salon, xem dịch vụ, đặt lịch, quản lý booking, thanh toán và đánh giá. |
| Merchant | Quản lý cửa hàng, dịch vụ, lịch làm việc và đơn đặt lịch. |
| Admin | Quản lý tài khoản, cửa hàng và hoạt động nền tảng. |

### 1.4. Định hướng phát triển

GLOWIE hướng đến xây dựng một hệ sinh thái Marketplace minh bạch, thuận tiện và hiệu quả, giúp khách hàng tiếp cận dịch vụ làm đẹp dễ dàng hơn, đồng thời hỗ trợ các cơ sở kinh doanh tối ưu hóa hoạt động vận hành và quản lý lịch hẹn.

---

## 2. Technology Stack

Dự án **Glowie (App Đặt Lịch Làm Đẹp)** được xây dựng bằng **Kotlin** theo kiến trúc **Clean Architecture + MVVM**, sử dụng bộ công cụ **Android Jetpack Compose** và nền tảng đám mây **Google Firebase**.

### 2.1. Ngôn ngữ & Công cụ phát triển
- **Ngôn ngữ chính:** Kotlin `2.0.21` (tích hợp Kotlin Compose Compiler Plugin)
- **IDE:** Android Studio (Ladybug `2024.2.1` trở lên)
- **Hệ thống Build:** Gradle `9.7.1` & Android Gradle Plugin (AGP) `8.8.0`
- **Java Toolchain:** JDK `17` (`JavaVersion.VERSION_17`)

### 2.2. Giao diện người dùng (UI) & Kiến trúc
- **Jetpack Compose (`compose-bom:2024.10.01`):** Thiết kế giao diện hiện đại cho 3 phân hệ (*Khách hàng/Customer*, *Chủ cửa hàng/Merchant*, *Quản trị viên/Admin*).
- **Material Design 3 & Material Icons Extended:** Hệ thống component, màu sắc và biểu tượng đồng bộ.
- **Navigation & Lifecycle:** `navigation-compose:2.8.5`, `lifecycle-viewmodel-compose:2.8.7`, `lifecycle-runtime-ktx:2.8.7`, `activity-compose:1.9.3`.
- **Dependency Injection:** Dagger Hilt `2.51.1` & `ViewModelFactory`.

### 2.3. Backend & Dịch vụ Đám mây (Firebase BOM `33.7.0`)
- **Firebase Authentication (`firebase-auth-ktx`):** Xác thực tài khoản người dùng.
- **Cloud Firestore (`firebase-firestore-ktx`):** Lưu trữ và lắng nghe thời gian thực dữ liệu người dùng, cửa hàng, gói hội viên, dịch vụ, lịch làm việc, khung giờ, đơn đặt lịch, ví điện tử, đánh giá, tin nhắn và cấu hình sàn.
- **Firebase Realtime Database:** Đồng bộ song song qua REST API (ảnh cửa hàng, thống kê sàn, trạng thái ví ký quỹ Escrow).
- **Firebase Cloud Storage (`firebase-storage-ktx`):** Lưu trữ ảnh salon và dịch vụ.
- **Firebase Cloud Messaging (`firebase-messaging-ktx`):** Nhận và hiển thị thông báo đẩy (`CustomerFcmService`).

### 2.4. Mạng, Hình ảnh, Định vị & Tác vụ nền
- **Kotlin Coroutines (`1.8.1`):** Xử lý bất đồng bộ và luồng dữ liệu thời gian thực (`Flow` / `StateFlow`).
- **Retrofit `2.11.0` & OkHttp `4.12.0`:** Kết nối REST API kèm `converter-gson` và `logging-interceptor`.
- **Coil Compose (`2.7.0`) & `LruCache`:** Tải và lưu đệm ảnh tối ưu bộ nhớ.
- **Google Maps & Location:** `maps-compose:4.4.1`, `play-services-maps:19.0.0`, `play-services-location:21.3.0` (định vị GPS tìm salon gần khách hàng).
- **WorkManager (`work-runtime-ktx:2.9.1`):** Lập lịch nhắc hẹn tự động trước giờ phục vụ.
- **Testing:** JUnit `4.13.2`, AndroidX JUnit `1.2.1`, Espresso `3.6.1`, Compose UI Test JUnit4.

---

## 3. System Requirements

### 3.1. Máy tính phát triển (Development Machine)
| Thành phần | Yêu cầu tối thiểu / Khuyến nghị |
| :--- | :--- |
| **Hệ điều hành** | Windows 10/11 (64-bit), macOS 12+, hoặc Linux (64-bit) |
| **Android Studio** | **Android Studio Ladybug (2024.2.1)** trở lên |
| **JDK** | **JDK 17** (JetBrains Runtime 17 đi kèm Android Studio hoặc OpenJDK 17) |
| **Gradle** | Gradle `9.7.1` (tự động nạp qua Gradle Wrapper) |
| **RAM** | Tối thiểu `8 GB` (Khuyến nghị `16 GB` trở lên khi chạy kèm Emulator) |
| **Ổ cứng trống** | Tối thiểu `10 GB` |

### 3.2. Android SDK
- **Compile SDK / Target SDK:** `API 35` (Android 15)
- **Minimum SDK (`minSdk`):** `API 24` (Android 7.0 Nougat trở lên)
- **Build-Tools:** `35.0.0+` kèm **Google Play Services**

### 3.3. Thiết bị chạy ứng dụng
- **Điện thoại Android thật:** Android 7.0 (`API 24`) trở lên, có kết nối Internet, bật GPS và cấp quyền Thông báo.
- **Máy ảo (Android Emulator):** API 30 – 35 sử dụng system image có **Google Play / Google APIs**.

---

## 4. Repository Structure

```text
applamdep-main/
├── app/                                        # Module ứng dụng Android chính
│   ├── build.gradle.kts                        # Cấu hình SDK, dependencies & plugins
│   ├── google-services.json                    # Cấu hình kết nối Firebase của module app
│   └── src/
│       ├── main/
│       │   ├── AndroidManifest.xml             # Khai báo quyền, Application, MainActivity & FCM Service
│       │   ├── java/
│       │   │   ├── com/applamdep/
│       │   │   │   ├── common/                 # Tầng đồng bộ dùng chung (FirebaseDatabaseService,
│       │   │   │   │                           # AppBookingSyncBridge, AppLocationManager, BookingTimeHelper...)
│       │   │   │   ├── customer/               # Phân hệ Khách hàng (core, data, domain, ui)
│       │   │   │   └── merchant/               # Phân hệ Chủ cửa hàng / Salon (core, data, domain, ui)
│       │   │   └── com/example/app_lam_dep/    # MainActivity, AuthScreen, CustomerHomeScreen,
│       │   │                                   # CategorySalonsScreen, AdminDashboardScreen & Theme
│       │   └── res/                            # Drawables, strings.xml, themes
│       ├── test/                               # Unit Tests kiểm thử nghiệp vụ (JUnit)
│       └── androidTest/                        # Instrumentation / UI Tests
├── gradle/                                     # Version Catalog (libs.versions.toml) & Gradle Wrapper
├── mock-payment-web/                           # Giao diện web mô phỏng thanh toán QR nạp ví
├── scripts/                                    # Công cụ seed dữ liệu & upload ảnh lên Firebase
├── csdl/                                       # Tài liệu dữ liệu tham chiếu
├── ghichu/                                     # Tài liệu hướng dẫn & ghi chú dự án
├── TAI_KHOAN_CAC_SHOP.md                       # Tài khoản kiểm thử các vai trò
├── build.gradle.kts                            # Cấu hình Gradle gốc
├── settings.gradle.kts                         # Khai báo project & modules
└── gradlew / gradlew.bat                       # Script chạy Gradle Wrapper
```

---

## 5. Installation

1. **Tải mã nguồn về máy:**
   ```bash
   git clone https://github.com/ndhthuong67/GLOWIE.git
   cd app_lam_dep
   ```
   *(Hoặc tải file ZIP từ GitHub và giải nén ra thư mục cục bộ; trên Windows khuyến nghị đặt ngoài thư mục đồng bộ OneDrive để tránh khóa file tạm khi build).*

2. **Mở dự án trong Android Studio:**
   - Mở **Android Studio** -> chọn **Open** -> trỏ tới thư mục gốc `applamdep-main` (chứa `settings.gradle.kts`) -> nhấn **OK**.

3. **Kiểm tra cấu hình JDK 17:**
   - Vào **File > Settings > Build, Execution, Deployment > Build Tools > Gradle**.
   - Đảm bảo **Gradle JDK** đang chọn **JDK 17** (*JetBrains Runtime 17*), nhấn **Apply > OK**.

---

## 6. Firebase Configuration

### 6.1. Cấu hình theo môi trường được cấp quyền sẵn
1. Nhận tệp `google-services.json` hợp lệ từ quản trị viên dự án (Project ID: `glow-prestige-89308`).
2. Đặt tệp vào đúng đường dẫn `app/google-services.json`.
3. Đảm bảo `package_name` trong tệp khớp với `applicationId` là `"com.example.app_lam_dep"`.
4. Không chia sẻ công khai khóa cấu hình ra ngoài phạm vi môi trường được cấp quyền.

### 6.2. Cấu hình môi trường Firebase riêng (nếu triển khai độc lập)
1. Tạo Project trên [Firebase Console](https://console.firebase.google.com/), thêm ứng dụng Android với package `com.example.app_lam_dep` và tải `google-services.json` mới đặt vào `app/google-services.json`.
2. Bật các dịch vụ trên Firebase Console:
   - **Authentication** (Email/Password)
   - **Cloud Firestore** & **Realtime Database** (cập nhật lại `RTDB_BASE_URL` tương ứng trong `FirebaseDatabaseService.kt` / `FirebaseApiClient.kt`)
   - **Cloud Storage** & **Cloud Messaging (FCM)**
3. Cấp quyền đọc/ghi (`Security Rules`) phù hợp cho môi trường kiểm thử.

---

## 7. Build & Run

### 7.1. Chạy từ Android Studio
1. Nhấn **Sync Project with Gradle Files** và đợi đồng bộ hoàn tất (`CONFIGURE SUCCESSFUL`).
2. Kết nối điện thoại Android thật (đã bật **USB Debugging**) hoặc khởi động **Android Emulator** (API 24 – 35 có Google Play).
3. Chọn cấu hình **`app`** -> nhấn **Run 'app'** (`Shift + F10`).
4. Cấp quyền **Thông báo** và **Vị trí (GPS)** khi ứng dụng khởi chạy lần đầu.

### 7.2. Chạy bằng dòng lệnh (CLI)
- **Windows (PowerShell / CMD):**
  ```powershell
  .\gradlew.bat compileDebugKotlin testDebugUnitTest
  .\gradlew.bat assembleDebug
  .\gradlew.bat installDebug
  ```
- **macOS / Linux:**
  ```bash
  ./gradlew compileDebugKotlin testDebugUnitTest
  ./gradlew assembleDebug
  ./gradlew installDebug
  ```
- **Vị trí file APK sau khi xuất:** `app/build/outputs/apk/debug/app-debug.apk`

---

## 8. Test Account

### 8.1. Tài khoản kiểm thử

Ứng dụng hỗ trợ các vai trò người dùng Customer, Merchant và Admin. Tài khoản kiểm thử được sử dụng để kiểm tra chức năng tương ứng với từng phân hệ.

| Vai trò | Mục đích kiểm thử |
|---------|-------------------|
| Customer | Kiểm tra đăng ký, đăng nhập, tìm kiếm dịch vụ, đặt lịch, thanh toán và quản lý booking. |
| Merchant | Kiểm tra quản lý cửa hàng, dịch vụ, lịch làm việc và xử lý booking. |
| Admin | Kiểm tra chức năng quản trị và quản lý dữ liệu nền tảng. |

### 8.2. Cách nhận tài khoản

- Tài khoản kiểm thử được cung cấp bởi quản trị viên hoặc nhóm phát triển.
- Thông tin đăng nhập được lưu trữ trong tài liệu `TAI_KHOAN_CAC_SHOP.md` hoặc kênh chia sẻ riêng được cấp quyền.
- Người kiểm thử cần sử dụng đúng tài khoản tương ứng với vai trò cần đánh giá.
| Nhóm Tài Khoản | Vai Trò | Email Đăng Nhập | Mật Khẩu |
|:---|:---:|:---|:---:|
| **Quản trị viên (Admin)** | Admin | `admin@gmail.com` | `admin` |
| **Khách hàng mẫu** | Customer | `khach@gmail.com` | `khach` |
| **Salon mẫu dùng nhanh** | Merchant | `salon@gmail.com` | `salon` |

### 8.3. Lưu ý bảo mật

- Không công khai email, mật khẩu hoặc thông tin xác thực trên GitHub.
- Không sử dụng tài khoản kiểm thử để thực hiện các giao dịch thực tế.
- Không thay đổi dữ liệu dùng chung nếu chưa được nhóm phát triển cho phép.
- Nếu không thể đăng nhập, liên hệ quản trị viên để được cấp hoặc kiểm tra lại tài khoản.

---

## 9. Known Issues

Một số lỗi và giới hạn có thể tồn tại trong phiên bản MVP hiện tại:

| STT | Vấn đề | Mô tả |
|-----|--------|-------|
| 1 | Phụ thuộc kết nối Internet | Các chức năng sử dụng Firebase cần có kết nối Internet để truy xuất và đồng bộ dữ liệu. |
| 2 | Đồng bộ dữ liệu | Dữ liệu giữa các phân hệ Customer, Merchant và Admin có thể cập nhật chậm trong một số tình huống mạng không ổn định. |
| 3 | Thông báo đẩy | Thông báo có thể không được gửi hoặc nhận ngay lập tức nếu thiết bị hạn chế quyền thông báo hoặc dịch vụ FCM gặp sự cố. |
| 4 | Định vị cửa hàng | Chức năng tìm kiếm cửa hàng gần vị trí hiện tại phụ thuộc vào GPS và quyền truy cập vị trí của thiết bị. |
| 5 | Thanh toán | Chức năng thanh toán QR sử dụng môi trường mô phỏng, chưa được xem là hệ thống thanh toán thương mại hoàn chỉnh. |
| 6 | Khả năng tương thích | Giao diện và hiệu năng có thể khác nhau tùy theo cấu hình thiết bị Android. |
| 7 | Dữ liệu kiểm thử | Dữ liệu cửa hàng, dịch vụ và tài khoản có thể được giới hạn theo môi trường Firebase được cấp quyền. |

### 9.1. Giới hạn của phiên bản MVP

- Ứng dụng hiện tập trung vào các chức năng cốt lõi của Marketplace.
- Chưa đảm bảo khả năng mở rộng cho lượng người dùng và giao dịch lớn.
- Một số chức năng phụ thuộc vào cấu hình và dịch vụ bên thứ ba.
- Chưa thay thế hoàn toàn các quy trình vận hành thực tế của một nền tảng thương mại điện tử quy mô lớn.

---

## 10. Troubleshooting

Phần này hướng dẫn xử lý một số lỗi thường gặp trong quá trình cài đặt, build và chạy ứng dụng GLOWIE.

| STT | Lỗi thường gặp | Nguyên nhân | Cách khắc phục |
|-----|----------------|-------------|----------------|
| 1 | Gradle Sync Failed | Phiên bản Gradle hoặc JDK không tương thích. | Kiểm tra Gradle JDK và sử dụng JDK 17 theo cấu hình dự án. |
| 2 | Missing google-services.json | Thiếu tệp cấu hình Firebase. | Kiểm tra và đặt `google-services.json` vào thư mục `app/`. |
| 3 | Firebase Authentication Failed | Sai thông tin đăng nhập hoặc cấu hình Authentication chưa hợp lệ. | Kiểm tra tài khoản và phương thức Email/Password trên Firebase Console. |
| 4 | Firebase Permission Denied | Firebase Security Rules không cho phép truy cập dữ liệu. | Kiểm tra quyền đọc/ghi và cấu hình Security Rules. |
| 5 | App Cannot Connect to Firebase | Thiết bị mất Internet hoặc cấu hình Firebase không chính xác. | Kiểm tra kết nối mạng và thông tin cấu hình Firebase. |
| 6 | Location Not Available | Chưa bật GPS hoặc chưa cấp quyền vị trí. | Bật GPS và cấp quyền Location cho ứng dụng. |
| 7 | Push Notification Not Received | Chưa cấp quyền thông báo hoặc FCM chưa hoạt động đúng. | Kiểm tra quyền Notifications và cấu hình Firebase Cloud Messaging. |
| 8 | Emulator Cannot Run App | Máy ảo không tương thích hoặc thiếu Google Play Services. | Sử dụng Android Emulator có Google Play / Google APIs, API 30–35. |
| 9 | Gradle Build Failed | Dependencies chưa được tải đầy đủ hoặc Gradle cache gặp lỗi. | Kiểm tra Internet, chạy Sync Project with Gradle Files và thử Clean Project. |
| 10 | App Crashes on Startup | Lỗi cấu hình, dữ liệu hoặc exception khi khởi chạy. | Kiểm tra Logcat trong Android Studio để xác định nguyên nhân. |

### 10.1. Một số thao tác khắc phục nhanh

**Làm mới Gradle:**

1. Mở Android Studio.
2. Chọn `File > Sync Project with Gradle Files`.
3. Chờ quá trình đồng bộ hoàn tất.

**Làm sạch và Build lại dự án:**

1. Chọn `Build > Clean Project`.
2. Chọn `Build > Rebuild Project`.
3. Kiểm tra kết quả Build.

**Kiểm tra lỗi Firebase:**

1. Kiểm tra tệp `app/google-services.json`.
2. Xác nhận package name chính xác.
3. Kiểm tra trạng thái các dịch vụ Firebase.
4. Kiểm tra quyền truy cập dữ liệu trên Firebase Console.

**Kiểm tra lỗi ứng dụng:**

1. Mở tab `Logcat` trong Android Studio.
2. Chọn thiết bị đang chạy ứng dụng.
3. Lọc theo mức độ `Error`.
4. Xác định Exception và Stack Trace để xử lý.

Nếu các phương pháp trên không giải quyết được vấn đề, liên hệ nhóm phát triển và cung cấp thông báo lỗi hoặc Logcat để được hỗ trợ.