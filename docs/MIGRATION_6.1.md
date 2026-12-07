# ESP-IDF 6.1 Migration Guide

**Status**: 🚧 In Progress — builds pass for all targets, runtime testing pending  
**Branch**: `feature/esp-idf-6.1`  
**Target Version**: ESP-IDF v6.1.1  
**Previous Version**: ESP-IDF v5.5.2

## Migration Checklist

### Phase 1: Preparation ✅

- [x] Create feature branch
- [x] Document current configuration
- [x] Install ESP-IDF v6.1.1 (note: installed with `esp32` target only — run `./install.sh esp32s2,esp32s3` for full S2/S3 tooling, e.g. OpenOCD)
- [x] Read official migration guide
- [x] Analyze component compatibility

### Phase 2: Configuration Updates ✅

- [x] `sdkconfig.defaults` (ESP32) — `idf.py save-defconfig` on v6.1.1 produces no changes
- [x] `sdkconfig.defaults.esp32.debug` — no changes
- [x] `sdkconfig.defaults.esp32s3.debug` — no changes (`CONFIG_TSL2561_ENABLE=y` is reported as redundant)
- [x] `sdkconfig.defaults.esp32s2.debug` — no changes
- [ ] Run menuconfig to verify new options

### Phase 3: Build Testing ✅

- [x] Build for ESP32 target (17% free in app partition)
- [x] Build for ESP32-S3 target (25% free)
- [x] Build for ESP32-S2 target (83% free)
- [x] Analyze build warnings (see "Open items")
- [x] Document compilation errors (see "Changes Made")

### Phase 4: API Fixes ✅

- [x] ESP-LCD: `espressif/esp_lcd_ili9341` bumped `^1.0` → `^2.1.0` (v2.x supports the v6.x `rgb_ele_order` API)
- [x] `ns2009.c` / `tsl2561` — already on the new `driver/i2c_master.h` API, no change needed
- [x] LVGL — builds with LVGL 9.6 (deprecation warnings only)
- [x] Ethernet drivers moved to Component Registry
- [x] cJSON / esp-mqtt moved to Component Registry

### Phase 5: Runtime Testing ⏳ (Pending)

- [ ] Flash firmware to ESP32
- [ ] Test MQTT connectivity
- [ ] Test WiFi/Ethernet (ESP32-EVB internal EMAC + LAN87xx, ESP32-S3-ETH W5500)
- [ ] Test sensor module
- [ ] Test relay control
- [ ] Test LCD display (if available)
- [ ] Test CLI commands
- [ ] Verify NTP sync + timezone (`setenv("TZ")`/`tzset()`) — default C library is now picolibc

## Changes Made

### Components moved out of ESP-IDF core

| Was (v5.5) | Now (v6.1) | Where declared |
| --- | --- | --- |
| `json` | `espressif/cjson` | `idf_component.yml` of `main`, `lcd_ctrl`, `mqtt_ctrl`, `relay_ctrl`, `sensor_ctrl` (public), `sys_ctrl`, `template_ctrl` |
| `mqtt` | `espressif/mqtt` | `modules/mqtt_ctrl/idf_component.yml` |
| `esp_eth_phy_new_ip101/rtl8201/lan87xx/dp83848/ksz80xx` | `espressif/ip101`, `rtl8201`, `lan87xx`, `dp83848`, `ksz80xx` | `modules/eth_ctrl/idf_component.yml` (conditional) |
| W5500 / DM9051 / KSZ8851SNL SPI drivers | `espressif/w5500`, `dm9051`, `ksz8851snl` | `modules/eth_ctrl/idf_component.yml` (conditional) |
| `espressif/esp_lcd_ili9341` `^1.0` (v1.x uses removed `rgb_endian`) | `espressif/esp_lcd_ili9341` `^2.1.0` | `modules/lcd_ctrl/idf_component.yml` |

A dependency declared in `main/idf_component.yml` (even with `public: true`) is **not** visible to
sibling components in `modules/`. Each module that includes `cJSON.h` declares `espressif/cjson` itself.

### Source code

- `eth_ctrl.c` — explicit includes of the per-chip driver headers (no longer pulled in by `esp_eth.h`);
  PHY selection by `ETH_CTRL_PHY_*` kept; W5500 ≥ 2.0 config fields moved to `w5500_config.base`.
- `eth_ctrl/Kconfig.inc` — removed `select ETH_SPI_ETHERNET_*` (symbols no longer exist); added hidden
  `ETH_CTRL_PHY_DRIVER` / `ETH_CTRL_SPI_DRIVER` strings used by `idf_component.yml` rules.
- `wifi_ctrl.c` — task macros renamed to `WIFI_CTRL_*`: `esp_wifi.h` in v6.x defines `WIFI_TASK_STACK_SIZE`.
- `lcd_ctrl/CMakeLists.txt` — sources compiled only with `CONFIG_LCD_CTRL_ENABLE` (fixes the
  `#error` on ESP32-S2, where the component is still registered via main's early expansion).
- `ili9341v.c` — `#include "esp_lcd_panel_commands.h"`.

### Configuration

- `idf_component.yml`: `idf: '>=6.1'`, dependency versions pinned with `^`.
- sdkconfig headers reference ESP-IDF 6.1.1.

## Open items

- `ETH_CTRL_PHY_MODEL` default is `IP101`, while `sdkconfig.defaults` selects `LAN87XX` (ESP32-EVB) and
  `docs/ETH_CTRL.md` lists ESP32-EVB with IP101 — verify against the board schematic.
- RMII clock is no longer configured in Kconfig (`CONFIG_ETH_RMII_CLK_*` removed); the default
  `ETH_ESP32_EMAC_DEFAULT_CONFIG()` uses `EMAC_CLK_EXT_IN` on GPIO0 — verify on ESP32-EVB.
- LVGL 9.6 deprecates `lv_obj_add_flag/remove_flag(obj, LV_OBJ_FLAG_HIDDEN)` → `lv_obj_set_hidden()` (~60 warnings).
- Unused functions: `create_clock_col`, `create_relay_panel` (`ui_main_screen.c`), `ethctrl_DeInitEthernet` (`eth_ctrl.c`).
- `COMPILER_DISABLE_DEFAULT_ERRORS` no longer exists — `-Werror` is on by default in v6.x.

## Notes

- v6.x default C library is **picolibc** (`CONFIG_LIBC_PICOLIBC=y`), toolchain is GCC 15 with `-std=gnu23`.
- All three chipsets (ESP32, S2, S3) are supported in v6.1.1.

## References

- [ESP-IDF 6.0 Migration Guide](https://docs.espressif.com/projects/esp-idf/en/v6.1.1/esp32/migration-guides/release-6.x/6.0/index.html)
- [ESP-IDF 6.1 Migration Guide](https://docs.espressif.com/projects/esp-idf/en/v6.1.1/esp32/migration-guides/release-6.x/6.1/index.html)
- [ESP-IDF v6.1.1 Release Notes](https://github.com/espressif/esp-idf/releases/tag/v6.1.1)
- [esp-eth-drivers](https://github.com/espressif/esp-eth-drivers)
