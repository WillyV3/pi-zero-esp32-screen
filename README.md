# pi-zero-esp32-screen

A Claude Code plugin for developing on the Orange Pi Zero 2W + Freenove ESP32-S3 (FNK0104) USB CDC peripheral platform.

This plugin gives Claude the context it needs to work on this specific hardware setup without rediscovering gotchas around serial protocol timing, display rendering, mic capture, and firmware constraints.

## Hardware Requirements

This plugin is built for a **very specific hardware setup**:

| Component | Model | Notes |
|-----------|-------|-------|
| **Single-board computer** | [Orange Pi Zero 2W](http://www.orangepi.org/html/hardWare/computerAndMicrocontrollers/details/Orange-Pi-Zero-2W.html) | Allwinner H618, quad-core ARM Cortex-A53, 2GB RAM, runs Armbian |
| **Peripheral board** | [Freenove FNK0104 ESP32-S3](https://github.com/Freenove/Freenove_ESP32_S3_WROOM_Board) | Non-touch variant with 320x240 ILI9341 TFT display |
| **Audio codec** | ES8311 | On the FNK0104 board, I2S interface for mic + speaker |
| **Connection** | USB-C cable | OPi to ESP32 via USB CDC serial (no WiFi, no GPIO wiring) |

The ESP32 acts as a **dumb peripheral** -- the Orange Pi sends binary commands over USB CDC to drive the display, capture mic audio, control LED, and read buttons. All intelligence runs on the OPi.

### What's on the ESP32

- 320x240 TFT display (ILI9341, BGR565)
- ES8311 audio codec (mic + speaker via I2S)
- WS2812B RGB LED (1x)
- 4 GPIO buttons
- Amplifier on GPIO 1 (active LOW)

### What's on the Orange Pi

- Armbian (Debian 13 Trixie)
- Go binary that orchestrates everything
- All 40-pin GPIO headers available (ESP32 connects via USB only)
- Tailscale for fleet networking

## What This Plugin Provides

A single skill (`pi-zero-esp32-screen`) that auto-activates when you're working on this hardware platform. It covers:

- **USB CDC binary protocol** -- packet format, command/response table, timing constraints
- **Display rendering** -- delta rendering pattern (only send changed pixels), strip sizing, byte order
- **Mic capture** -- I2S core affinity, firmware constraints, serial contention with display
- **Sprite animation** -- 16x16 source pixels scaled 8x, pre-computed frames, pose system
- **Firmware gotchas** -- Serial.flush() kills throughput, read_payload chunking, PSRAM requirements
- **Build/deploy workflow** -- cross-compile Go for ARM64, deploy via scp + systemd

## Hard-Won Knowledge

This plugin encodes lessons that took hours to debug:

1. **Never send display commands while mic is active** -- corrupts serial packets every time
2. **Delta rendering** for animation -- diff source pixels, send only changed 8x8 blocks (~136 bytes vs 32KB full frame)
3. **8-row strips with 12ms pacing** for full frame draws -- 16-row strips garble, single 32KB packets timeout
4. **I2S mic reads must be on Core 1** -- same core as `i2s.begin()`, Core 0 returns garbage
5. **No Serial.flush() in firmware** -- blocks on every packet, kills display throughput

## Install

```bash
claude plugins add /path/to/pi-zero-esp32-screen
```

Or from GitHub:
```bash
claude plugins add WillyV3/pi-zero-esp32-screen
```

## License

MIT
