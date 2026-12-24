# Internet Monitor 3.2.5-test Universal

One firmware supports both ILI9341 and ST7789 displays on the 2.8″ ESP32-2432S028R (CYD).

[Install via USB](https://fraland71.github.io/InternetMonitor/) · [Download merged firmware](firmware/InternetMonitor_3.2.5-test_Universal.merged.bin) (ESP32, offset 0x0)

Use Chrome or Edge on a computer. Connect the board with a USB data cable, click Install and select its serial port. The full 4 MB image erases saved Wi-Fi, display and calibration settings. Keep your Wi-Fi details handy.

## 3.2.5 test build

The monitor checks connectivity every 10 seconds. The percentage shows successful checks out of the last six, or fewer during startup. After a successful check, two or more failures in that window trigger UNSTABLE. A failed check is shown immediately. Weak Wi-Fi and slow HTTP responses are shown separately.

The + and − buttons in Logger Settings change the CSV interval. Changes are saved after you release the screen and pause for 1.5 seconds, or when you leave settings. This update also changes CPU monitoring to address reported restarts. Hardware validation is pending.

[Download the Arduino sketch](InternetMonitor_3.2.5_Test.zip). Extract the folder and keep `build_opt.h` beside the sketch. It enables software SPI for SdFat without changing other projects. Built with Arduino ESP32 4.0.0, ESP32-WROOM-DA, 4 MB, Minimal SPIFFS, Adafruit GFX 2.0.1, ILI9341 1.7.1, ST7735/ST7789 1.12.0, BusIO 1.17.4, XPT2046 Touchscreen 1.4 and SdFat Adafruit Fork 2.3.103.

[Previous 3.2.3 USB image](firmware/InternetMonitor_3.2.3_Universal.merged.bin). The separate OTA preview is unchanged.

## Display setup

At first boot, tap to switch display drivers or wait 8 seconds for the next preview. When the screen looks correct, press and hold for 2 seconds to save. To choose again, hold the screen during reset until DISPLAY SETUP appears.

## What’s new since 2.5

- A single installer replaces the two display-specific downloads.
- Save CSV logs to a FAT32 microSD card. Choose the logging interval and keep one file or start a new one each day.
- Open the local web dashboard using the device IP address or mDNS name to view readings and download logs.
- Check RAM usage and estimated CPU activity. Set the time zone and optional night dimming (22:00–06:00) under MONITOR → Time / Dim.
- Tap OFF to turn off the backlight while monitoring continues. Tap again to return to the same page.
- View Francesco Landi’s credits on the web dashboard or under MONITOR → Credits.

## Connection monitoring

Check connection health and HTTP response time over 24 hours. HTTP time measures latency, not download speed.

Developed by Francesco Landi · © 2026
