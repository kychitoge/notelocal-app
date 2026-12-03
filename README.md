<div align="center">

<img src="./assets/logo.png" alt="NoteLocal Logo" width="240" />

<h3>Ghi chú, giữ cục bộ. · Your notes, kept local.</h3>

[![Release](https://img.shields.io/badge/Release-v0.6.0-1A73E8?style=flat-square)](https://github.com/kychitoge/notelocal-app/releases)
[![Android](https://img.shields.io/badge/Android-7.0%2B-3DDC84?style=flat-square&logo=android&logoColor=white)](https://github.com/kychitoge/notelocal-app/releases)
[![Offline-First](https://img.shields.io/badge/100%25-Offline_First-success?style=flat-square)](#tiếng-việt)
[![License](https://img.shields.io/badge/License-Free_Personal_Use_(Closed_Source)-lightgrey?style=flat-square)](./LICENSE)

[Tiếng Việt](#tiếng-việt) · [English](#english)

</div>

---

## Tiếng Việt

**NoteLocal** là ứng dụng ghi chú và danh sách việc cần làm **100% cục bộ** dành cho Android. Miễn phí sử dụng cá nhân, không tài khoản, không đám mây, không theo dõi.

> [!NOTE]
> Trang này dùng để tải bản cài đặt Android chính thức, xem hướng dẫn sử dụng và gửi phản hồi cho NoteLocal.

### Tính năng chính

- **Ghi chú & Việc cần làm:** Tạo ghi chú nhanh, danh sách kiểm tra (checklist), nhãn màu, `#thẻ`, ghim ghi chú quan trọng, lưu trữ và thùng rác.
- **Đồng bộ qua Wi-Fi:** Gửi và nhận ghi chú trực tiếp giữa điện thoại và các thiết bị khác trong cùng mạng Wi-Fi mà không cần Internet.
- **Giữ an toàn khi sửa trùng:** Nếu bạn sửa cùng một ghi chú trên hai thiết bị, ứng dụng giữ lại cả hai bản để bạn đối chiếu, không làm mất nội dung.
- **Sao lưu `.zip` ngoại tuyến:** Đóng gói toàn bộ ghi chú thành một tệp `.zip` để cất giữ hoặc khôi phục khi đổi điện thoại mới.

### Tải về và cài đặt

**Yêu cầu:** Android 7.0 trở lên.

1. Mở trang [Releases](https://github.com/kychitoge/notelocal-app/releases), cuộn xuống mục **Assets** và tải tệp `NoteLocal-v0.6.0-android-release.apk`.
2. Mở tệp `.apk` vừa tải trên điện thoại Android và chọn **Cài đặt**.
   - *Mẹo:* Nếu Android hiện thông báo chặn cài đặt từ trình duyệt/trình quản lý tệp, hãy bấm **Cài đặt** → bật **Cho phép từ nguồn này** → quay lại bấm **Cài đặt**.

> [!IMPORTANT]
> **Lưu ý khi nâng cấp từ các bản thử nghiệm cũ (`v0.4.0` / `v0.5.0`):**  
> Phiên bản `v0.6.0` sử dụng chữ ký phát hành chính thức nên không cài đè được lên bản thử nghiệm trước đó. Hãy sao lưu ghi chú (hoặc gửi sang máy khác), gỡ bản cũ rồi cài đặt `v0.6.0`. Từ phiên bản này trở đi, mọi bản cập nhật sau sẽ cài đè trực tiếp mà không mất dữ liệu.

<details>
<summary>Tùy chọn (dành cho người dùng nâng cao): Kiểm tra tính toàn vẹn tệp tải về</summary>

Tải kèm `SHA256SUMS.txt` tại mục **Assets** và chạy lệnh đối chiếu:

```powershell
# Windows (PowerShell)
Get-FileHash .\NoteLocal-v0.6.0-android-release.apk -Algorithm SHA256
Get-Content .\SHA256SUMS.txt
```

```bash
# Linux / macOS
sha256sum -c SHA256SUMS.txt
```

</details>

### Quyền riêng tư

- **Không máy chủ đám mây:** Ghi chú chỉ nằm trên thiết bị của bạn, không gửi ra bên ngoài.
- **Quyền mạng Wi-Fi:** Chỉ dùng để tìm và chia sẻ ghi chú với các thiết bị khác trong cùng mạng Wi-Fi.
- **Bảo quản tệp sao lưu:** Tệp `.zip` không đặt mật khẩu, hãy lưu trữ ở nơi an toàn.

### Tài liệu & Báo lỗi

- [Hướng dẫn Sao lưu & Đồng bộ Wi-Fi](./docs/BACKUP_AND_SYNC.md)
- [Nhật ký phiên bản](./CHANGELOG.md)
- [Bảo mật & Quyền riêng tư](./SECURITY.md)
- [Giấy phép sử dụng (miễn phí cá nhân, mã nguồn đóng)](./LICENSE)

Gặp lỗi hoặc có góp ý? Hãy gửi phản hồi tại trang [Hỗ trợ / Báo lỗi](https://github.com/kychitoge/notelocal-app/issues) (cần tài khoản GitHub) kèm tên máy, phiên bản Android và các bước tái hiện lỗi.

> [!CAUTION]
> **Không đính kèm tệp sao lưu `.zip` cá nhân** hoặc ảnh chụp chứa ghi chú riêng tư khi báo lỗi công khai.

---

## English

**NoteLocal** is a **100% local-first** note-taking and checklist app for Android. Free for personal use — no accounts, no cloud servers, and no tracking.

> [!NOTE]
> This page hosts official Android downloads, user guides, and bug reporting for NoteLocal.

### Key Features

- **Notes & Checklists:** Create notes, interactive checklists, color labels, `#hashtags`, pin important notes, archive, and trash.
- **Wi-Fi Sync:** Send and receive notes directly between your phone and other devices on the same Wi-Fi network without internet access.
- **Safe Edit Merging:** If the same note is edited on two devices, NoteLocal keeps both versions so nothing gets lost.
- **Offline `.zip` Backup:** Export all your notes into a single `.zip` file and restore them anytime you switch devices.

### Download & Install

**Requirements:** Android 7.0 or newer.

1. Open [Releases](https://github.com/kychitoge/notelocal-app/releases), scroll to **Assets**, and download `NoteLocal-v0.6.0-android-release.apk`.
2. Open the downloaded `.apk` file on your Android device and tap **Install**.
   - *Tip:* If Android blocks installation from your browser or file manager, tap **Settings** → enable **Allow from this source** → go back and tap **Install**.

> [!IMPORTANT]
> **Upgrading from earlier test builds (`v0.4.0` / `v0.5.0`):**  
> Version `v0.6.0` uses the official release signature, so Android cannot install it directly over older test builds. Please back up your notes (or sync them to another device), uninstall the old test app, and then install `v0.6.0`. Future updates will install smoothly on top without data loss.

<details>
<summary>Optional (advanced): Verify download integrity</summary>

Download `SHA256SUMS.txt` from **Assets** and run:

```powershell
# Windows (PowerShell)
Get-FileHash .\NoteLocal-v0.6.0-android-release.apk -Algorithm SHA256
Get-Content .\SHA256SUMS.txt
```

```bash
# Linux / macOS
sha256sum -c SHA256SUMS.txt
```

</details>

### Privacy

- **No cloud servers:** Your notes stay strictly on your device and are never uploaded externally.
- **Wi-Fi permissions:** Used only to find and share notes with your own devices on the same Wi-Fi network.
- **Keep backups safe:** `.zip` backup files are not password-protected, so store them in a secure place.

### Guides & Support

- [Backup & Wi-Fi Sync Guide](./docs/BACKUP_AND_SYNC.md#english)
- [Changelog](./CHANGELOG.md#english)
- [Security & Privacy](./SECURITY.md#english)
- [License (free personal use, closed-source)](./LICENSE)

Found a bug or have feedback? Submit a report on our [Issues](https://github.com/kychitoge/notelocal-app/issues) page (requires a GitHub account) with your device model, Android version, and steps to reproduce.

> [!CAUTION]
> **Never attach personal `.zip` backup files** or screenshots containing private notes to public issues.
