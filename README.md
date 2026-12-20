# Dell Inspiron 3501 · macOS Tahoe 26

**OpenCore 1.0.9 x64 · Intel Core i5-1135G7 · Iris Xe · Realtek RTL8852CE**

Trích từ cấu hình R1 chạy trên Dell với Tahoe 26.7.3 (25G342). Bản xuất này chưa được boot lại trên máy khác. Đã loại bỏ trình khởi động phụ, các kext không bật và dữ liệu gỡ lỗi chứa đường dẫn cá nhân trong VoodooGPIO, RealtekBluetoothFirmware và VoodooI2CHID. VoodooI2CHID được ký lại ad hoc.

## Tải EFI · v0.1.0

[**Tải gói EFI cho Dell (.zip)**](https://github.com/chanh1911/Dell-Inspiron-3501-RTL8852CE-Tahoe/releases/download/v0.1.0/Dell-Inspiron-3501-RTL8852CE-Tahoe-v0.1.0.zip) · [Ghi chú bản thử nghiệm](https://github.com/chanh1911/Dell-Inspiron-3501-RTL8852CE-Tahoe/releases/tag/v0.1.0)

Chọn tệp có tên **Dell-Inspiron-3501-RTL8852CE-Tahoe-v0.1.0.zip** trong mục Assets. Tệp Source code do GitHub tạo chỉ chứa tài liệu. Kiểm tra SHA-256 của tệp ZIP trước khi giải nén.

```text
a8ebab8605828d5372549ff8c430ecdd32007eb11a79f0ef57a4574898bbcf02
```

> **Trước khi boot** — Tạo SMBIOS riêng và thử từ USB. Gói này chỉ chứa EFI cùng tài liệu. Bạn cần chuẩn bị riêng bộ cài macOS hoặc ổ đã có Tahoe.

## Cấu hình và giới hạn

- [RTLAirLink và RTLAirBridge 1.1.1](https://github.com/xnpty/RTLAirLink/releases/tag/v1.1.1) đi cùng IOSkywalkFamily và IO80211FamilyLegacy. Giữ đúng thứ tự nạp. Không ghép với bộ kext Wi-Fi Intel hoặc BroadTek.
- Bluetooth USB `0BDA:0852` dùng RealtekBluetoothFirmware 1.0.3d3 và BlueToolFixup 2.7.3. Tùy chọn `-btlfxa2dpcheck` đã giúp AirPods phát âm thanh trên máy nguồn. Vẫn từng có lỗi hết thời gian quét, ngắt kết nối và khởi động lại dịch vụ. Cấu hình quét mở rộng, tác vụ phục hồi và tiện ích mạng cài trong macOS không đi kèm EFI.
- Audio dùng layout 68. Trackpad dùng VoodooI2CHID tùy chỉnh. Bản WhateverXe tùy chỉnh bật `-wex-tgl-gsync-trial` và `-wex-tgl-hold-render-wake`. Đã từng có [lỗi treo GPU và WindowServer](https://github.com/b00t0x/WhateverXe/issues/249) trên phần cứng tương tự. Chưa xác nhận khắc phục hoàn toàn.

## Chuẩn bị và khởi động

1. Sao lưu dữ liệu, EFI và cài đặt BIOS. Nếu bật BitLocker, lưu [khóa khôi phục](https://support.microsoft.com/en-us/windows/security/encryption/find-your-bitlocker-recovery-key) trước khi đổi BIOS. Không xóa TPM.
2. Giải nén vào thư mục riêng. Kiểm tra gói trước khi sửa bằng `shasum -a 256 -c SHA256SUMS.txt` trên macOS. Xem phiên bản driver trong [KEXTS.txt](KEXTS.txt).
3. Dùng [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) với **MacBookPro16,2**. Trong `EFI/OC/config.plist → PlatformInfo → Generic`, điền SystemSerialNumber, MLB và SystemUUID riêng. Đặt ROM kiểu Data gồm 6 byte từ địa chỉ MAC ổn định của chính máy. Bản chia sẻ để trống ba chuỗi và đặt ROM về sáu byte 0. Không đăng lại tệp đã cá nhân hóa.
4. Chạy ocvalidate cùng phiên bản với OpenCore sau khi sửa. Chép thư mục EFI vào gốc phân vùng EFI FAT32 của USB. Kiểm tra `EFI/BOOT/BOOTx64.efi` và `EFI/OC/config.plist`. Không chép đè EFI Windows.
5. Dùng UEFI. Cấu hình thử yêu cầu tắt Secure Boot của firmware. Chỉ thử trên thiết bị bạn được phép quản lý. Dùng F12 trên Dell để chọn USB UEFI. Chọn bộ cài hoặc phân vùng macOS. Nhấn Space để hiện mục phụ.
6. Sau khi vào macOS, xem [WhateverXe Graphics 0.4.6](https://github.com/b00t0x/WhateverXe-Graphics/releases/tag/v0.4.6) cho WhateverXe 0.8.7. Gói hỗ trợ Metal và [phần mềm mic TGLDmic](https://github.com/labrouss/TGLDmic/releases/tag/v0.5.0) cài riêng. Kiểm tra Metal, Wi-Fi, Bluetooth, USB, touchpad, loa, mic, pin, ngủ và đánh thức trước khi cân nhắc dùng ổ trong.

## Bảo mật và khôi phục

Cấu hình dùng driver cộng đồng, SecureBootModel Disabled và giảm bảo vệ SIP (`03080000`). OpenCore có thể ghi NVRAM dù khởi động từ USB. Chỉ thử sau khi đánh giá rủi ro. Nếu lỗi, tắt máy, rút USB, khôi phục BIOS và chọn Windows Boot Manager hoặc EFI gốc. Không đặt lại NVRAM tùy tiện.

## Báo lỗi

Ghi rõ model, BIOS, CPU, mã GPU và Wi-Fi, phiên bản SSD, build macOS, bước tái hiện và ảnh lỗi. Che serial, UUID, MAC, tên mạng và thông tin tài khoản trước khi chia sẻ.

## Nguồn

[OpenCorePkg](https://github.com/acidanthera/OpenCorePkg) · [WhateverXe](https://github.com/b00t0x/WhateverXe) · [Lilu](https://github.com/acidanthera/Lilu) · [VirtualSMC](https://github.com/acidanthera/VirtualSMC) · [AppleALC](https://github.com/acidanthera/AppleALC) · [VoodooI2C](https://github.com/VoodooI2C/VoodooI2C) · [BlueToolFixup](https://github.com/acidanthera/BrcmPatchRAM) · [RealtekBluetoothFirmware](https://github.com/thegwchr/RealtekBluetoothFirmware)

Mỗi thành phần giữ giấy phép của dự án gốc. Bản v0.1.0 đã kiểm tra cấu trúc bằng ocvalidate 1.0.9. Kết quả này chưa xác nhận tương thích phần cứng.

