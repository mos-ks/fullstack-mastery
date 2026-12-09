# Device firmware

Clients decision, as of 2026-11. Back to the [Clients index](../clients.md). Re-verify versions, licences and prices before committing.

*Which firmware framework should a connected ESP32-class gadget use, and how should it update itself and sign in to the backend?*

For a product-grade ESP32 device the default is Espressif's own ESP-IDF (C, FreeRTOS): first access to every chip feature, a dual-partition OTA with rollback, secure boot, flash encryption and per-device key storage. Arduino and MicroPython are faster to start but weaker for security and power; Rust (esp-hal) is promising but Wi-Fi is not yet stable; Zephyr fits multi-vendor fleets. Since 2025-08 the EU radio rules (RED, EN 18031) require baseline security for connected radio devices, and CRA vulnerability reporting applies from 2026-09, so signed updates and per-device credentials are no longer optional for anything you sell.

## Recommendation

- **Default:** ESP-IDF (current service-phase release), A/B OTA over HTTPS with rollback, signed images, per-device credentials in encrypted NVS
- **Runner-up:** Rust with esp-hal + Embassy (once esp-radio Wi-Fi is stable); Zephyr for multi-vendor fleets
- **Switch when (most common):** One-week prototype → Arduino or MicroPython; Home Assistant sensor → ESPHome; mixed MCU vendors → Zephyr
- **Why:**
  - esp_https_ota + bootloader rollback lets a bad image revert itself; the device confirms health before marking the new slot valid
  - Secure Boot v2 or signed-app verification means only images signed with your offline key boot or install, even if the OTA server is compromised
  - Device sign-in: one revocable credential per device, issued at pairing (a short-lived pairing code shown in the app, like OAuth device flow RFC 8628), stored in encrypted NVS, exchanged for short-lived access tokens; mTLS with a per-device key in the Digital Signature peripheral is the stronger variant
  - RED/EN 18031 (since 2025-08) and the CRA (reporting since 2026-09, full obligations 2027-12) expect secure updates, no default passwords and vulnerability handling for products you place on the EU market
- **Choose otherwise when:**
  - Prototype or lab gadget in a week → Arduino-ESP32 or MicroPython
  - Rust-fluent and the device needs no Wi-Fi audio streaming yet → esp-hal + Embassy
  - Mixed Nordic/ST/ESP fleet or need an LTS RTOS process → Zephyr + MCUboot
  - Home-automation sensor feeding Home Assistant → ESPHome
  - Need a hosted device cloud with fleet OTA and you accept a vendor → ESP RainMaker or a device-management SaaS (Golioth, Memfault)

## Options

| Option | What | License | Hosting | Best for | Avoid if |
|---|---|---|---|---|---|
| **ESP-IDF** | Espressif's official C SDK on FreeRTOS with Wi-Fi/BLE stacks, OTA, security features and CMake tooling. | Apache-2.0 | library | Battery-powered or product-grade ESP32 devices that need OTA and security | A one-week prototype where security and power do not matter yet |
| **Arduino-ESP32 (Arduino IDE / PlatformIO / pioarduino)** | Arduino API layered on ESP-IDF; can also run as an ESP-IDF component. | LGPL-2.1 | library | Prototypes and hobby devices | You need secure boot, low power or a long-maintained product |
| **Zephyr RTOS** | Linux Foundation RTOS with device tree, many vendors' chips, MCUboot for OTA. | Apache-2.0 | library | Fleets spanning several MCU vendors or that need long-term-support RTOS processes | You only ship ESP32 and want every chip feature |
| **Rust on ESP (esp-hal no_std, or esp-idf-svc on std)** | Espressif-backed bare-metal Rust HAL with Embassy async; or Rust bindings over ESP-IDF. | MIT OR Apache-2.0 | library | New devices by Rust-fluent developers who accept some API churn | You need stable Wi-Fi plus audio plus OTA now |
| **MicroPython / CircuitPython** | Python interpreters for microcontrollers; CircuitPython is Adafruit's beginner-focused fork. | MIT | library | Prototypes, lab tools, education | Battery life, real-time audio or security matter |
| **ESPHome** | YAML-configured firmware generator for ESP32/ESP8266, tied to Home Assistant. | MIT / GPL-3.0 (parts) | library | Home-automation sensors and switches | The device is a product with its own backend and UX |

## Pros and cons

- **ESP-IDF** (very mature; v6.0 2026-03 (in 12-month service phase), v5.5 in maintenance since 2026-07; each release supported 30 months)
  - Pros: Full chip support: PSRAM, low-power modes, I2S audio, SD, e-paper SPI, ULP coprocessor · esp_https_ota with A/B app partitions and bootloader rollback if a new image fails its self-test · Secure Boot v2 (signed images), flash encryption, encrypted NVS and the Digital Signature peripheral for keys the firmware cannot read · Clear support policy; builds locally in a pinned Docker image
  - Cons: C and FreeRTOS: memory safety and concurrency bugs are on you · More boilerplate and slower iteration than Arduino or MicroPython · Major-version migrations (5.x → 6.0) touch drivers and build config
- **Arduino-ESP32 (Arduino IDE / PlatformIO / pioarduino)** (mature; 3.3.x on ESP-IDF 5.5; official PlatformIO platform stuck on 2.x, community 'pioarduino' platform tracks 3.x)
  - Pros: Huge library ecosystem (displays, sensors); fastest to a working prototype · Can drop into ESP-IDF APIs when needed
  - Cons: Hides power management, partitioning and security config · Library quality varies; blocking-loop style scales poorly · PlatformIO tooling split
- **Zephyr RTOS** (very mature project (4.4 2026, 3.7 LTS); Espressif support good but some features (secure boot, flash encryption) only via Espressif's MCUboot port)
  - Pros: One codebase across Nordic, ST, NXP and Espressif · Strong security process, SBOM tooling, MCUboot and mcumgr update tooling
  - Cons: Steeper learning curve (device tree, Kconfig, west) · ESP32 Wi-Fi/BLE and power features lag ESP-IDF
- **Rust on ESP (esp-hal no_std, or esp-idf-svc on std)** (esp-hal 1.0 2025-10 (only core drivers stable: GPIO, UART, SPI, I2C); esp-radio Wi-Fi/BLE still 1.0 beta)
  - Pros: Memory safety and async (Embassy) without an RTOS · Vendor-backed since 2025; good fit for agents that write strict typed code
  - Cons: Wi-Fi/BLE APIs not stable yet; many drivers behind the 'unstable' feature · OTA, secure boot and audio need more glue than in ESP-IDF · esp-idf-svc (std) inherits ESP-IDF but adds a binding layer
- **MicroPython / CircuitPython** (mature; MicroPython 1.27 2025-12 on ESP-IDF 5.5)
  - Pros: REPL and instant iteration; Python skills transfer · Good for sensors, displays and teaching
  - Cons: Higher RAM and power use; garbage-collector pauses hurt audio · No first-class secure boot/flash-encryption story; OTA is DIY · Interpreter size limits app size
- **ESPHome** (very mature in the smart-home niche)
  - Pros: No code for common sensors and relays; built-in OTA and Home Assistant API
  - Cons: Custom UIs, audio pipelines and own backends are awkward

## Traps

- Unsigned OTA images: HTTPS protects the transport, not a compromised server; sign images and verify on the device
- Device secrets in plain files (SD card, unencrypted flash): anyone with the device reads them; use encrypted NVS or the Digital Signature peripheral
- One shared API key baked into every firmware image: one teardown compromises the fleet; issue per-device, revocable credentials
- Enabling Secure Boot or flash encryption eFuses on the only test board without a plan: it is irreversible; rehearse on a spare and keep the signing key offline and backed up
- Marking a new OTA slot valid before the app has proven it can reach the backend: rollback never triggers
- Skipping certificate validation (or `CONFIG_ESP_HTTPS_OTA_ALLOW_HTTP`) during development and shipping it
- Staying on an ESP-IDF release past its 30-month support window
- Assuming the CRA only applies from 2027: actively exploited vulnerabilities and severe incidents must be reported within 24 hours since 2026-09-11 for products on the EU market
- Using MicroPython or Arduino for an always-on battery device and discovering deep-sleep and power issues late

## Sources

- [ESP-IDF versions and support periods](https://docs.espressif.com/projects/esp-idf/en/v6.0/esp32/versions.html), 2026-03
- [ESP-IDF 6.0 announcement](https://www.espressif.com/en/news/ESP_IDF_6.0), 2026-03
- [ESP-IDF OTA updates (rollback)](https://docs.espressif.com/projects/esp-idf/en/stable/esp32s3/api-reference/system/ota.html), 2026
- [ESP-IDF Secure Boot v2](https://docs.espressif.com/projects/esp-idf/en/stable/esp32s3/security/secure-boot-v2.html), 2026
- [arduino-esp32 3.3.0 release (ESP-IDF 5.5)](https://github.com/espressif/arduino-esp32/releases/tag/3.3.0), 2025-07
- [Espressif Zephyr support status](https://developer.espressif.com/software/zephyr-support-status/), 2026
- [MCUboot release notes](https://docs.mcuboot.com/release-notes.html), 2026
- [esp-hal 1.0 announcement](https://developer.espressif.com/blog/2025/10/esp-hal-1/), 2025-10
- [MicroPython changelog (v1.27.0)](https://micropython.org/resources/micropython-ChangeLog.txt), 2025-12
- [ESPHome](https://esphome.io/), 2026
