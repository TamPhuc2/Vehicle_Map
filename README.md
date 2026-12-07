# MotoMap — Smart Motorcycle Navigation & Safety System
*Hệ thống dẫn đường thông minh & Cảnh báo an toàn cho xe máy*

---

## 🌐 Language / Ngôn ngữ
- [English](#-english)
- [Tiếng Việt](#-tiếng-việt)

---

# 🇬🇧 English

MotoMap is an open-source, automotive-grade motorcycle navigation and rider safety system powered by ESP32 microcontrollers. With an onboard GPS receiver, 6-axis IMU, and an SPI color display, MotoMap delivers standalone turn-by-turn navigation without requiring continuous smartphone screen usage.

```
       +-----------------------------------------------------------+
       |                     M O T O M A P                         |
       |                                                           |
       |  [GPS Module] ----(UART)----> [ESP32 Microcontroller]     |
       |  [IMU Sensor] -----(I2C)---->       |       |             |
       |                                     |       +-> [ST7789 IPS Display]
       |  [Smartphone Hotspot] <--(Wi-Fi)----+       |
       |         |                                   +-> [Web UI / LittleFS]
       |         v
       |  [Vercel Relay -> Cloudflare Worker]
       |         v
       |  [Zalo Bot Platform] ------> [Emergency Relatives' Zalo]
       +-----------------------------------------------------------+
```

### 🚀 Hardware Edition

**[ESP32-S3 N16R8 Edition (`n16r8_ver`)](n16r8_ver/README.md)**:
- **Hardware:** ESP32-S3 DevKitC-1 (16 MB Flash, 8 MB Octal PSRAM), ST7789 320×240 IPS, NEO-6M GPS, MPU-6050 IMU, pushbutton (`GPIO 14`).
- **Navigation:** Heading-Up rotating map, 400×400 double-buffering in PSRAM via DMA SPI (zero flicker), plus **Assisted Origin** from Web Portal before NEO-6M acquires a fix.
- **Offline Storage:** 6.69 MB LittleFS for route pre-fetching and offline map caching.
- **OTA Updates:** Safe Dual-Bank OTA (4.5 MB `app0`/`app1`) supporting **Web OTA**, **ArduinoOTA**, and **Cloud HTTPS OTA** (GitHub Releases / Cloudflare R2 with SHA-256 verification).
- **Safety & SOS:** FreeRTOS Core 0 fall detection (MPU-6050, 50 Hz) + Core 1 **Display Arbitration FSM** (30 s SOS countdown locking the screen, auto-cancel when vehicle is righted `< 40°` for 2 s or hold `GPIO 14` for 3 s, automated Zalo SOS dispatch & persistent `SOS DA GUI` screen).
- **Web UI:** Responsive dark dashboard with collapsible sidebar and Developer Mode.

### 📱 Web Portal & Technical Docs
- **Web Portal:** Connect your smartphone browser to the device Wi-Fi (`http://192.168.4.1/`) or scan the dynamic QR code on the LCD to select destinations, set an assisted origin, cache offline maps, and configure emergency contacts.
- **Documentation:** [n16r8_ver/README.md](n16r8_ver/README.md) · [ARCHITECTURE_AND_ALGORITHMS.md](n16r8_ver/ARCHITECTURE_AND_ALGORITHMS.md) · [Technical Onboarding (`docs/`)](n16r8_ver/docs/README.md)

---

# 🇻🇳 Tiếng Việt

MotoMap là hệ thống dẫn đường độc lập và cảnh báo an toàn thông minh dành cho xe máy trên nền tảng vi điều khiển ESP32. Kết hợp module định vị GPS, cảm biến IMU 6 trục và màn hình màu SPI độ sáng cao, MotoMap mang đến trải nghiệm dẫn đường từng khúc cua tự chủ mà không làm nóng hay hao pin điện thoại.

### 🚀 Phiên bản phần cứng

**[Phiên bản ESP32-S3 N16R8 (`n16r8_ver`)](n16r8_ver/README.md)**:
- **Phần cứng:** ESP32-S3 DevKitC-1 (16 MB Flash, 8 MB Octal PSRAM), ST7789 320×240 IPS, GPS NEO-6M, IMU MPU-6050, nút nhấn rời (`GPIO 14`).
- **Dẫn đường:** Bản đồ xoay theo hướng xe (Heading-Up), double-buffering 400×400 trong PSRAM qua DMA SPI (không giật hình), hỗ trợ **Assisted Origin** lấy điểm xuất phát từ điện thoại trong lúc chờ NEO-6M bắt fix.
- **Bản đồ Offline:** Phân vùng LittleFS 6.69 MB tải trước và lưu trữ bản đồ dọc lộ trình.
- **Nạp từ xa (OTA):** Cấu trúc Dual-Bank an toàn (4.5 MB `app0`/`app1`), hỗ trợ **Web OTA**, **ArduinoOTA** qua Wi-Fi và **Cloud HTTPS OTA** (GitHub Releases / Cloudflare R2 kèm kiểm tra SHA-256).
- **An toàn & SOS:** Cảm biến MPU-6050 phát hiện té ngã trên FreeRTOS Core 0 (50 Hz) + **Display Arbitration FSM** trên Core 1 (đếm ngược 30 s chiếm trọn LCD, tự hủy khi dựng xe thẳng `< 40°` trong 2 s hoặc giữ `GPIO 14` 3 s, hết 30 s dừng dẫn đường, gửi Zalo SOS và giữ màn hình `SOS DA GUI`).
- **Web UI:** Giao diện Dark theme hiện đại, thanh bên thu gọn (Sidebar) và phân quyền Chế độ Nhà phát triển.

### 📱 Giao diện Web Portal & Tài liệu kỹ thuật
- **Web Portal:** Mở trình duyệt kết nối Wi-Fi của thiết bị (`http://192.168.4.1/`) hoặc quét mã QR động trên màn hình để chọn điểm đến, đặt điểm xuất phát hỗ trợ, tải bản đồ offline và cài đặt số Zalo cứu hộ.
- **Tài liệu:** [n16r8_ver/README.md](n16r8_ver/README.md) · [ARCHITECTURE_AND_ALGORITHMS.md](n16r8_ver/ARCHITECTURE_AND_ALGORITHMS.md) · [Tài liệu chi tiết (`docs/`)](n16r8_ver/docs/README.md)
