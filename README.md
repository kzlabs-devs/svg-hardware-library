# SVG Hardware Library

> **Millimeter-accurate (`1 unit = 1 mm`, `2.54 mm` pitch) vector diagrams for modern MCUs, FPGAs, displays, debuggers, and power modules.**  
> Built by **[Kaze Labs](https://github.com/kzlabs-devs)** for clean GitHub documentation, wiring guides, tutorials, and Fritzing-compatible schematics.

---

## Design Standard

Every SVG in this repository follows a consistent engineering specification so components align cleanly on the same canvas:

- **Physical Scale (`1:1 mm`):** `viewBox` coordinates map directly to millimeters with standard `2.54 mm` (`0.1"`) header pitch.
- **Clean Layer Structure (`<g>`):** Grouped into `layer-pcb`, `layer-componentes`, `layer-pines`, and `layer-etiquetas` for effortless editing in Inkscape, CorelDRAW, Illustrator, or code.
- **Unfolded / External Pinouts:** Boards with cramped silkscreens, bottom labels, or dual-row headers (e.g., `XIAO ESP32-C6`, `Tang Nano 20K`, `WCH-LinkE`, `NUCLEO-F401RE`, `CYD 2.8"`, `DFPlayer Mini`) expose color-coded external pin labels so every connection is readable at a glance.
- **Consistent Color Coding:** Red (`5V` / `VIN`), Orange (`3V3`), Dark/Black (`GND`), Blue (`I2C`), Purple (`SPI`), Teal/Green (`UART`).

---

## Gallery (23 Components)

### MCUs & FPGAs (`boards/mcus_and_fpgas/`)

| Board | Preview | File |
| :--- | :---: | :--- |
| **WeAct BluePill+ (`STM32F103C8/CB`)** | <img src="./boards/mcus_and_fpgas/weact_bluepill_svg.svg" width="240" alt="BluePill+" /> | [`weact_bluepill_svg.svg`](./boards/mcus_and_fpgas/weact_bluepill_svg.svg) |
| **WeAct `STM32G474CEU6`** | <img src="./boards/mcus_and_fpgas/weact_stm32g474_svg.svg" width="240" alt="STM32G474" /> | [`weact_stm32g474_svg.svg`](./boards/mcus_and_fpgas/weact_stm32g474_svg.svg) |
| **WeAct `STM32WB55CGU6`** | <img src="./boards/mcus_and_fpgas/weact_stm32wb55_svg.svg" width="240" alt="STM32WB55" /> | [`weact_stm32wb55_svg.svg`](./boards/mcus_and_fpgas/weact_stm32wb55_svg.svg) |
| **STM32 `NUCLEO-F401RE` (Nucleo-64)** | <img src="./boards/mcus_and_fpgas/stm32_nucleo_64_f401re_svg.svg" width="280" alt="NUCLEO-F401RE" /> | [`stm32_nucleo_64_f401re_svg.svg`](./boards/mcus_and_fpgas/stm32_nucleo_64_f401re_svg.svg) |
| **Seeed Studio `XIAO ESP32-C6`** | <img src="./boards/mcus_and_fpgas/seeed_studio_xiao_esp32c6_svg.svg" width="180" alt="XIAO ESP32-C6" /> | [`seeed_studio_xiao_esp32c6_svg.svg`](./boards/mcus_and_fpgas/seeed_studio_xiao_esp32c6_svg.svg) |
| **TENSTAR `TS-ESP32-S3` (1.14" TFT + IMU)** | <img src="./boards/mcus_and_fpgas/tenstar_ts_esp32_s3_tft_1_14_svg.svg" width="200" alt="TS-ESP32-S3" /> | [`tenstar_ts_esp32_s3_tft_1_14_svg.svg`](./boards/mcus_and_fpgas/tenstar_ts_esp32_s3_tft_1_14_svg.svg) |
| **Sipeed `Tang Nano 20K` FPGA** | <img src="./boards/mcus_and_fpgas/sipeed_tang_nano_20k_fpga_svg.svg" width="280" alt="Tang Nano 20K" /> | [`sipeed_tang_nano_20k_fpga_svg.svg`](./boards/mcus_and_fpgas/sipeed_tang_nano_20k_fpga_svg.svg) |

---

### Programmers & Debug Tools (`boards/programmers_and_tools/`)

| Tool | Preview | File |
| :--- | :---: | :--- |
| **WeAct Mini Debugger `ST-Link V2`** | <img src="./boards/programmers_and_tools/weact_mini_debugger_stlink_v2_svg.svg" width="220" alt="ST-Link V2" /> | [`weact_mini_debugger_stlink_v2_svg.svg`](./boards/programmers_and_tools/weact_mini_debugger_stlink_v2_svg.svg) |
| **`WCH-LinkE` Programmer (RISC-V / SWD)** | <img src="./boards/programmers_and_tools/wch_linke_programmer_svg.svg" width="240" alt="WCH-LinkE" /> | [`wch_linke_programmer_svg.svg`](./boards/programmers_and_tools/wch_linke_programmer_svg.svg) |
| **WeAct USB-to-UART `CH343P`** | <img src="./boards/programmers_and_tools/weact_usb2uart_ch343p_svg.svg" width="200" alt="CH343P" /> | [`weact_usb2uart_ch343p_svg.svg`](./boards/programmers_and_tools/weact_usb2uart_ch343p_svg.svg) |
| **WeAct USB-to-UART `CH343P` (2×5 header)** | <img src="./boards/programmers_and_tools/weact_usb2uart_ch343p_2x5_svg.svg" width="200" alt="CH343P 2x5" /> | [`weact_usb2uart_ch343p_2x5_svg.svg`](./boards/programmers_and_tools/weact_usb2uart_ch343p_2x5_svg.svg) |

---

### Displays & HMI Modules (`boards/displays/`)

| Display | Preview | File |
| :--- | :---: | :--- |
| **WeAct OLED 0.96" `128×64` I2C** | <img src="./boards/displays/weact_oled_0_96_128x64_svg.svg" width="180" alt="WeAct OLED 0.96" /> | [`weact_oled_0_96_128x64_svg.svg`](./boards/displays/weact_oled_0_96_128x64_svg.svg) |
| **TENSTAR OLED 0.96" `SSD1315` I2C** | <img src="./boards/displays/tenstar_oled_0_96_ssd1315_svg.svg" width="180" alt="TENSTAR OLED 0.96" /> | [`tenstar_oled_0_96_ssd1315_svg.svg`](./boards/displays/tenstar_oled_0_96_ssd1315_svg.svg) |
| **OLED 0.91" `128×32` I2C** | <img src="./boards/displays/oled_0_91_128x32_i2c_svg.svg" width="220" alt="OLED 0.91" /> | [`oled_0_91_128x32_i2c_svg.svg`](./boards/displays/oled_0_91_128x32_i2c_svg.svg) |
| **TFT IPS 0.96" `80×160` (`ST7735S`)** | <img src="./boards/displays/tft_0_96_ips_st7735s_80x160_svg.svg" width="200" alt="TFT 0.96" /> | [`tft_0_96_ips_st7735s_80x160_svg.svg`](./boards/displays/tft_0_96_ips_st7735s_80x160_svg.svg) |
| **TFT IPS 1.47" `172×320` (`ST7789`)** | <img src="./boards/displays/tft_1_47_st7789_172x320_svg.svg" width="220" alt="TFT 1.47" /> | [`tft_1_47_st7789_172x320_svg.svg`](./boards/displays/tft_1_47_st7789_172x320_svg.svg) |
| **TFT Bar 2.79" `142×428` (`NV3007`)** | <img src="./boards/displays/tft_2_79_nv3007_142x428_svg.svg" width="280" alt="TFT 2.79" /> | [`tft_2_79_nv3007_142x428_svg.svg`](./boards/displays/tft_2_79_nv3007_142x428_svg.svg) |
| **WeAct TFT 2.8" `240×320` Touch** | <img src="./boards/displays/weact_tft_2_8_240x320_touch_svg.svg" width="240" alt="WeAct TFT 2.8" /> | [`weact_tft_2_8_240x320_touch_svg.svg`](./boards/displays/weact_tft_2_8_240x320_touch_svg.svg) |
| **`ESP32-2432S028` (`CYD` 2.8" Touch)** | <img src="./boards/displays/esp32_2432s028_cyd_2_8_svg.svg" width="280" alt="CYD 2.8" /> | [`esp32_2432s028_cyd_2_8_svg.svg`](./boards/displays/esp32_2432s028_cyd_2_8_svg.svg) |
| **WeAct E-Paper 2.9" B/W/R (`296×128`)** | <img src="./boards/displays/weact_e_paper_2_9_b_w_r_svg.svg" width="280" alt="E-Paper 2.9" /> | [`weact_e_paper_2_9_b_w_r_svg.svg`](./boards/displays/weact_e_paper_2_9_b_w_r_svg.svg) |

---

### Power & Audio (`boards/power_and_audio/`)

| Module | Preview | File |
| :--- | :---: | :--- |
| **`TP4056` USB-C Charger + DC-DC Boost** | <img src="./boards/power_and_audio/tp4056_usb_c_boost_dc_dc_svg.svg" width="180" alt="TP4056 Boost" /> | [`tp4056_usb_c_boost_dc_dc_svg.svg`](./boards/power_and_audio/tp4056_usb_c_boost_dc_dc_svg.svg) |
| **`LM2596` 3A Buck Converter w/ Voltmeter** | <img src="./boards/power_and_audio/lm2596_buck_3a_con_volt_metro_svg.svg" width="240" alt="LM2596" /> | [`lm2596_buck_3a_con_volt_metro_svg.svg`](./boards/power_and_audio/lm2596_buck_3a_con_volt_metro_svg.svg) |
| **`DFPlayer Mini` MP3 V3.0 (`MP3-TF-16P`)** | <img src="./boards/power_and_audio/dfplayer_mini_v3_0_svg.svg" width="180" alt="DFPlayer Mini" /> | [`dfplayer_mini_v3_0_svg.svg`](./boards/power_and_audio/dfplayer_mini_v3_0_svg.svg) |

---

## License

Released under the [MIT License](./LICENSE). Free to use in documentation, tutorials, papers, and hardware projects.
