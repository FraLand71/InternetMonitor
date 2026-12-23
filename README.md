# Internet Monitor 3.2.3 Universal

One firmware supports both ILI9341 and ST7789 displays on the 2.8″ ESP32-2432S028R (CYD).

[Install via USB](https://fraland71.github.io/InternetMonitor/) · [Download merged firmware](firmware/InternetMonitor_3.2.3_Universal.merged.bin) (ESP32, offset 0x0)

Use Chrome or Edge on a computer. Connect the board with a USB data cable, click Install and select its serial port. Installation may erase saved settings.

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
