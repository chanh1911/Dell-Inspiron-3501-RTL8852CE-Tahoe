# Dell Inspiron 3501 · macOS Tahoe 26

**OpenCore 1.0.9 · Intel Core i5-1135G7 · Iris Xe (8086:9A49) · Realtek RTL8852CE**

## Tải bản EFI tham khảo · 29/12/2026

[**Tải tệp ZIP**](https://github.com/chanh1911/Dell-Inspiron-3501-RTL8852CE-Tahoe/releases/download/v0.1.0/Dell-3501-EFI-Reference-2026-12-29.zip) · [Trang Release](https://github.com/chanh1911/Dell-Inspiron-3501-RTL8852CE-Tahoe/releases/tag/v0.1.0)

Bản xuất từ cấu hình đang dùng trên Dell với macOS Tahoe **26.7.3 (25G342)**. ZIP gồm `config.plist`, 14 SSDT và danh sách phiên bản kext hiện tại. Serial, MLB, UUID và MAC đã được loại bỏ. Chọn tệp `Dell-3501-EFI-Reference-2026-12-29.zip`, không chọn mục Source code do GitHub tạo.

**Không phải EFI boot sẵn.** Gói không chứa trình khởi động OpenCore, driver UEFI, kext binaries hay bộ cài macOS. Không dùng ZIP này để chép đè EFI đang chạy. Bản xuất đã qua ocvalidate 1.0.9, chưa được boot thử.

## Trạng thái máy nguồn

- Đồ họa: WhateverXe 0.9.0 và CASyncFix 0.9.0. Giao diện đôi lúc còn khựng hoặc treo; chưa xác nhận xử lý dứt điểm.
- Wi-Fi: RTLAirLink 1.1.1. iPhone Mirroring chưa hoạt động.
- Danh sách phiên bản được trích từ cấu hình nguồn nằm trong `KEXTS.txt` bên trong ZIP.

SHA-256: `8a67db2e5046f39ea4d5bf90bc8b573fd5097f79efac7abd53ab1187bc922227`

[OpenCorePkg](https://github.com/acidanthera/OpenCorePkg) · [WhateverXe](https://github.com/b00t0x/WhateverXe) · [RTLAirLink](https://github.com/xnpty/RTLAirLink) · [VoodooI2C](https://github.com/VoodooI2C/VoodooI2C)
