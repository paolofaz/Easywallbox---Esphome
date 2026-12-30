# EasyWallbox ESP32-WROOM-32 + OLED (community adaptation)

**Unofficial, read-only ESPHome adaptation** of [paolofaz/Easywallbox---Esphome](https://github.com/paolofaz/Easywallbox---Esphome). Original author: paolofaz. Keep the upstream `LICENSE` (MIT) in this fork.

## Hardware verified in one real installation

- Classic ESP32-WROOM-32 / ESP32-D0WD-V3, **4 MB flash**, ESP-IDF, ESPHome 2026.12.3.
- Integrated **SSD1306 128x64 I2C OLED**, SDA GPIO21, SCL GPIO22, address `0x3C`.
- eSolutions EasyWallbox over Bluetooth Low Energy (BLE).

## What was actually tested

- Firmware boots, Wi-Fi and ESPHome native API connect, Home Assistant discovers the node.
- BLE authentication succeeds; wallbox status, car connection and charging power reach Home Assistant.
- OLED displays Wi-Fi status, BLE authenticated status and charging power.
- During an actual charge: power was observed at **1.26 kW** and later **3.71/3.65 kW**; session duration advanced **1 to 2 minutes** and energy showed **0.1 kWh**.
- These are observations from one setup, **not a guarantee for other hardware**.

## Safety and limitations

- This variant is **read-only**: charge power, DPM and Start/Stop controls are not exposed and their actions are inert. The BLE command queue also rejects write commands except authentication and supported read requests.
- The tested wallbox reported **DPM Active: off**. The upstream Start/Stop mechanism requires an installed, enabled DPM meter; do not enable it without validating the electrical installation.
- The local web dashboard was removed to reduce resource use on the 4 MB board.
- Memory and long-term stability have not been independently benchmarked; build/flash on your own hardware before relying on it.

## Setup (private device only)

1. In ESPHome Device Builder, import `wallbox-esp32-wroom-oled.yaml` as a **new** device. Do not overwrite a working node until tested.
2. In `substitutions`, set `wifi_ssid`, `wallbox_mac` (actual BLE address, not the dummy) and `wallbox_pin` (4-digit **A:** field from your own QR code, not the **P:** pairing field).
3. In ESPHome `secrets.yaml`, define `wifi_password` and `api_key` (valid Base64 ESPHome native API encryption key). **Never commit secrets.yaml**.
4. Validate and compile; use USB for initial flashing. Check OLED, BLE and Home Assistant entities.
5. Do not use the dummy BLE address or authentication PIN to attempt real connection.

## Files

- `wallbox.yaml`: original upstream file, retained in the GitHub fork.
- `wallbox-esp32-wroom-oled.yaml`: adapted read-only firmware.
- `README.md`: this documentation.

## Attribution

Based on the project by **paolofaz**, licensed MIT. Please preserve the original LICENSE and upstream copyright notices. This adaptation is not endorsed by the upstream author.
