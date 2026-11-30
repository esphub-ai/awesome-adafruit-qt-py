# awesome-adafruit-qt-py

EspHub projects and firmware examples for Adafruit QT Py ESP32 series.

## Supported Boards

| Board ID | Model | SoC | Flash | PSRAM |
|---|---|---|---|---|
| `adafruit/qt-py-esp32-pico` | Adafruit QT Py ESP32 Pico | `esp32` | 8 MB (Quad) | Quad |
| `adafruit/qt-py-esp32-s3-8mb` | Adafruit QT Py ESP32-S3 8MB | `esp32s3` | 8 MB (Quad) | None |

## Projects

| Slug | Name | Boards | EspHub Project ID |
|---|---|---|---|
| `qt-py-esp32-pico-rgb-blink` | QT Py ESP32 Pico RGB Blink | `adafruit/qt-py-esp32-pico` | `3cbc3a84-0501-4063-a219-fca6602d33a2` |
| `qt-py-esp32-s3-8mb-rgb-blink` | QT Py ESP32-S3 8MB RGB Blink | `adafruit/qt-py-esp32-s3-8mb` | `96f79a63-5352-4606-bd08-8bf5a2cbe5ff` |

## Local Validation & Build

```bash
npm run validate
npm test
python3 scripts/build.py --all --out dist
```

## Return to EspHub Bootloader

For an in-app **Return to EspHub Bootloader** action, include `eh_agent.h` and call `eh_enter_bootloader()` after `eh_agent_start()` succeeds. The device restarts on success. If the call returns an error, report it in the application.
