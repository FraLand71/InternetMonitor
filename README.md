# Internet Monitor 3.3.1 Universal

One firmware supports both ILI9341 and ST7789 displays on the 2.8″ ESP32-2432S028R (CYD).

[Install via USB](https://fraland71.github.io/InternetMonitor/) · [Download merged firmware](firmware/InternetMonitor_3.3.1_Universal.merged.bin) (ESP32, offset 0x0)

Use Chrome or Edge on a computer. Connect the board with a USB data cable, click Install and select its serial port. The full 4 MB image erases saved Wi-Fi, display and calibration settings. Keep your Wi-Fi details handy.

## 3.3.1 · Wi-Fi updates (OTA)

If you have 3.2.6 or earlier, install 3.3.1 once via USB. With Wi-Fi connected and the clock synchronized, open MONITOR → Updates to check for new firmware. The device also checks daily. When NEW! Updates appears, choose Update now or Later. Keep power connected while the device verifies the download and restarts.

The device checks the application size and SHA-256 before switching partitions. Monitoring pauses during installation. A restart clears the in-memory history. OTA keeps saved preferences and microSD files.

## Local dashboard

Open the IP address shown in DATA LOGGER from a browser on the same network. Compare connection health and HTTP response time over 30 minutes, 1, 6, 12 or 24 hours. The newest samples appear on the left. The device records one sample per minute in RAM until it restarts. CSV logging on microSD uses its own interval.

The 4 MB merged image is for USB only. Never use the merged image for OTA.

SHA-256 `e9ecfece0150d776a3e9e071852f4b19140de2ea709e75046983d4e6aad7ecae`

[Download the Arduino sketch](InternetMonitor_3.3.1_Universal.zip). Extract the folder and keep `Release.h`, `MonitorOTA.h` and `build_opt.h` beside the sketch. It enables software SPI for SdFat without changing other projects. Build settings and libraries include Arduino ESP32 4.0.0, ESP32-WROOM-DA, 4 MB, Minimal SPIFFS, Adafruit GFX 2.0.1, ILI9341 1.7.1, ST7735/ST7789 1.12.0, BusIO 1.17.4, XPT2046 Touchscreen 1.4 and SdFat Adafruit Fork 2.3.103.

[Previous 3.2.6 USB image](firmware/InternetMonitor_3.2.6_Universal.merged.bin).

## Display setup

Tap to switch between ST7789 and ILI9341 or wait 8 seconds for the other preview. Hold for 2 seconds and release to confirm. On LANDSCAPE, tap to rotate 180° until the arrow points up. Hold again for 2 seconds and release. Touch the three calibration targets if prompted.

## What’s new since 2.5

- A single installer replaces the two display-specific downloads.
- Save CSV logs to a FAT32 microSD card. Choose the logging interval and keep one file or start a new one each day.
- Open the local web dashboard using the device IP address or mDNS name to view readings and download logs.
- Check RAM usage and estimated CPU activity. Set the time zone and optional night dimming (22:00–06:00) under MONITOR → Time / Dim.
- Tap OFF to turn off the backlight while monitoring continues. Tap again to return to the same page.
- View Francesco Landi’s credits on the web dashboard or under MONITOR → Credits.

## Connection monitoring

Check connection health and HTTP response time over 24 hours. HTTP time measures latency, not download speed.

Thanks to [@DaEggi](https://makerworld.com/it/@DaEggi/upload) for suggesting some of these features.

Developed by Francesco Landi · © 2026
