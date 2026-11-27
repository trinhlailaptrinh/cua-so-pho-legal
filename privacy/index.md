---
# Nguồn gốc: docs/privacy-policy.md trong repo app Cửa Sổ Phố. Sửa ở đó rồi chép sang đây; phần sau khối front matter này phải giống hệt từng chữ.
title: Chính sách quyền riêng tư — Cửa Sổ Phố
---

# Chính sách quyền riêng tư — Cửa Sổ Phố

Cập nhật lần cuối: 27/11/2026

Cửa Sổ Phố (sau đây gọi là "App") là app trên thanh menu của máy Mac: một khung cửa sổ pixel nhìn ra phố Việt nằm trên màn nền, kèm căn phòng và tiện ích (widget). App không có tài khoản, không có máy chủ riêng, không quảng cáo.

## 1. Tóm tắt

- App **không thu thập** thông tin định danh của bạn.
- App **không có** analytics, quảng cáo hay công cụ theo dõi, kể cả của bên thứ ba.
- App **không dùng vị trí của máy**. Thời tiết lấy theo toạ độ cố định của cảnh bạn chọn (Hội An, Sài Gòn, Đà Lạt, Hà Nội).
- Dữ liệu của App nằm trên máy, trong vùng riêng (sandbox) của App và tiện ích, và bị xoá khi bạn gỡ App.

## 2. Dữ liệu lưu trên máy

App lưu các dữ liệu sau trên máy Mac của bạn, chỉ để App và tiện ích hoạt động, không gửi đi nơi khác:

1. **Cài đặt**: cảnh đang chọn, cỡ và vị trí khung cửa, ghim lên trên các cửa sổ, bày căn phòng và màn hình bày, hiện biểu tượng trên Dock, tự đổi sang cảnh Tết, cảnh Noel (lưu trong UserDefaults).
2. **Thời tiết gần nhất** của từng cảnh, để khung cửa và tiện ích vẽ đúng trời khi chưa lấy được thời tiết mới.
3. **Mã sản phẩm đã mua** (ví dụ `pho.saigon`), để tiện ích chỉ vẽ cảnh bạn đã mở. App ghi mã này sau khi kiểm giao dịch với App Store.

Mục 2 và 3 nằm trong một tệp dùng chung giữa App và tiện ích của chính App (App Group). Khi bạn gỡ App, các dữ liệu này bị xoá theo.

## 3. Dịch vụ của Apple mà App dùng

- **WeatherKit (Apple Weather)**: App gửi tới Apple **toạ độ cố định của cảnh** (không phải vị trí của bạn) để lấy thời tiết hiện tại. App không dùng dịch vụ định vị, không xin quyền vị trí. Apple xử lý yêu cầu theo chính sách quyền riêng tư của Apple.
- **App Store (StoreKit)**: mua bộ cảnh và khôi phục giao dịch đều do Apple xử lý. App chỉ nhận kết quả giao dịch đã ký từ Apple để biết cảnh nào đã mở; App không thấy và không lưu thông tin thanh toán của bạn.
- **Mở khi đăng nhập**: chỉ khi bạn bật «Mở khi đăng nhập» trong menu, App đăng ký mở cùng macOS bằng dịch vụ của hệ thống (tắt lại trong menu hoặc Cài đặt Hệ thống). Mặc định tắt. Việc này không gửi dữ liệu đi đâu.

Ngoài WeatherKit và App Store, App không kết nối mạng.

## 4. Quyền truy cập

App không xin quyền vị trí, camera, micro, ảnh, danh bạ, lịch, ghi màn hình hay trợ năng. App chạy trong App Sandbox của macOS.

## 5. Không thu thập, không theo dõi, không chia sẻ

- Không có tài khoản hay đăng nhập.
- Không có analytics, quảng cáo hay SDK theo dõi.
- Không bán hay chia sẻ dữ liệu với bên thứ ba, vì chúng tôi không có dữ liệu của bạn.
- Bản kê quyền riêng tư của App và tiện ích (PrivacyInfo) khai báo: không theo dõi, không thu thập dữ liệu.

## 6. Trẻ em

App không thu thập dữ liệu của bất kỳ ai, kể cả trẻ em, và không chứa quảng cáo.

## 7. Thay đổi chính sách

Nếu chính sách thay đổi, chúng tôi cập nhật trang này và ngày ở đầu trang.

## 8. Liên hệ

Câu hỏi về quyền riêng tư hoặc cần hỗ trợ: xem [trang hỗ trợ](https://trinhlailaptrinh.github.io/cua-so-pho-legal/).

---

# Privacy Policy — Pho Window (English)

Last updated: 27 Nov 2026

Pho Window (Cửa Sổ Phố, "the App") is a Mac menu bar app: a pixel-art window onto a Vietnamese street on your desktop, with a matching room and widgets. No accounts, no servers of our own, no ads.

- **No data collection.** The App does not collect personally identifiable information. No analytics, advertising or tracking, including third parties.
- **No device location.** Weather is fetched for the fixed coordinates of the scene you pick (Hoi An, Saigon, Da Lat, Hanoi), never your Mac's location. The App does not use Location Services.
- **Stored on your Mac only** (in the sandbox of the App and its widget, deleted when you uninstall): (1) settings such as the chosen scene, window size and position, room mode, Dock icon, automatic Tet and Christmas scenes; (2) the latest weather for each scene; (3) the product IDs you have purchased, so the widget only draws unlocked scenes.
- **Apple services.** WeatherKit (Apple Weather) receives the scene's fixed coordinates to return the current weather. Purchases and Restore Purchases are handled by the App Store; the App only receives Apple-signed transaction results and never sees your payment details. Launch at login is off by default; if you turn it on in the menu, it uses a macOS system service and sends nothing. The App makes no other network connections.
- **Permissions.** The App requests no access to location, camera, microphone, photos, contacts, calendars, screen recording or accessibility. It runs in the macOS App Sandbox.
- **Children.** The App collects no data from anyone, including children, and contains no ads.
- **Contact.** For privacy questions or support, see our [support page](https://trinhlailaptrinh.github.io/cua-so-pho-legal/).
