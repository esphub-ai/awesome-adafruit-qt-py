# awesome-adafruit-qt-py

EspHub projects and firmware examples for Adafruit QT Py ESP32 series.

## On EspHub

[EspHub](https://esphub.ai) gives coding agents such as Claude Code, Codex, and Cursor MCP tools to build, wirelessly OTA-flash, roll back, and remotely access ESP32 boards.

- **Board pages:** [Adafruit QT Py ESP32-C3](https://esphub.ai/boards/adafruit/qt-py-esp32-c3) · [Adafruit QT Py ESP32 Pico](https://esphub.ai/boards/adafruit/qt-py-esp32-pico) · [Adafruit QT Py ESP32-S3 4MB Flash 2MB PSRAM](https://esphub.ai/boards/adafruit/qt-py-esp32-s3-4mb) · [Adafruit QT Py ESP32-S3 8MB](https://esphub.ai/boards/adafruit/qt-py-esp32-s3-8mb)
- **Browse:** [All Adafruit boards](https://esphub.ai/boards/adafruit) · [All ESP32 boards](https://esphub.ai/boards) · [All projects](https://esphub.ai/projects)

## Supported Boards

| Board ID | Model | SoC | Flash | PSRAM |
|---|---|---|---|---|
| `adafruit/qt-py-esp32-c3` | Adafruit QT Py ESP32-C3 | `esp32c3` | 4 MB (Quad) | None |
| `adafruit/qt-py-esp32-pico` | Adafruit QT Py ESP32 Pico | `esp32` | 8 MB (Quad) | Quad |
| `adafruit/qt-py-esp32-s3-4mb` | Adafruit QT Py ESP32-S3 4MB Flash 2MB PSRAM | `esp32s3` | 4 MB (Quad) | Quad |
| `adafruit/qt-py-esp32-s3-8mb` | Adafruit QT Py ESP32-S3 8MB | `esp32s3` | 8 MB (Quad) | None |

## Projects

| Slug | Name | Boards | EspHub Project ID |
|---|---|---|---|

## Local Validation & Build

```bash
npm run validate
npm test
python3 scripts/build.py --all --out dist
```

## Return to EspHub Bootloader

| Board | Recovery method |
|---|---|
| `adafruit/qt-py-esp32-c3` | In-app recovery |
| `adafruit/qt-py-esp32-s3-4mb` | In-app recovery |

For an in-app **Return to EspHub Bootloader** action, include `eh_agent.h` and call `eh_enter_bootloader()` after `eh_agent_start()` succeeds. The device restarts on success. If the call returns an error, report it in the application.
