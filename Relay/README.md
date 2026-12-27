<!-- OVERVIEW_START -->
> **4x SPST + 4x Latching-DPDT - IoTextra Relay**
>
> 4 SPST relays · 4 latching DPDT relays · state retained without coil power · LED state indication on all 8 channels
>
> SPST contacts 250 VAC / 30 VDC / 5 A, direct GPIO control · latching contacts max 250 VAC / 220 VDC, max 2 A, max 60 W / 125 VA, control via I²C → TCA9534 → DRV8837C
>
> Works with Raspberry Pi, Raspberry Pi Pico / Pico 2 (RP2040 / RP2350) and ESP32
>
> DIN-rail mounting: A 3D-printable DIN-rail mounting tray is available, <a href="https://www.printables.com/model/1802141-din-rail-mount-for-make-things-happy-iotextra">view on Printables</a>
>
> IoTextra Relay is an 8-channel relay output module with 4 SPST relays and 4 bistable (latching) DPDT relays. The SPST channels are driven directly from the host via lines AP0–AP3, while the latching channels are controlled over I²C through a TCA9534 I/O expander. Latching relays hold their position without coil power and survive a controller reboot or power loss. The second contact group of each latching relay drives an LED that shows its state, so only one contact group is brought out to the terminals. The board has state LEDs for all 8 channels, 5 V supply, a HOST connector, two Qwiic connectors, and 3.5 mm pitch terminal blocks.
>
> Part of the <a href="https://makethingshappy.io/collections/iotextra">IoTextra series</a>, which serves as a fundamental building block of our ecosystem and embodies the <a href="https://makethingshappy.io/pages/platform-philosophy-from-prototype-to-industrial-series">Make Things Happy Philosophy</a>. It is engineered to bridge the gap between rapid prototyping and industrial-grade reliability.
>
> Compatible with IoTsmart and IoTbase · <a href="https://github.com/makethingshappy/iotextra-digital/tree/main/Relay">Open Hardware</a>
>
> Hardware license: <a href="https://github.com/makethingshappy/iotextra-digital/blob/main/LICENSE_HARDWARE.md">CC BY-SA 4.0</a>
<!-- OVERVIEW_END -->

<!-- docs-sync:badges -->
[![Tasmota](https://img.shields.io/badge/Tasmota-d4680a)](#software) [![Home Assistant](https://img.shields.io/badge/Home%20Assistant-0d7ab5)](#software)

<!-- PRODUCT_START -->
## Buy IoTextra Relay

[IoTextra Relay at makethingshappy.io](https://makethingshappy.io/products/iotextra-relay)
<!-- PRODUCT_END -->

<!-- SOFTWARE_START -->
## Software

![Tasmota](https://img.shields.io/badge/Tasmota-d4680a)
- [IoTextra Relay Tasmota template for IoTsmart ESP32-S3](https://github.com/makethingshappy/IoThome/blob/main/Tasmota_Templates/IoTsmart_ESP32-S3.md#iotextra-relay)
- [IoTextra Relay Tasmota template for IoTsmart XIAO + XIAO ESP32-S3](https://github.com/makethingshappy/IoThome/blob/main/Tasmota_Templates/IoTsmart_XIAO_XIAO-ESP32-S3.md#iotextra-relay)
- [IoTextra Relay Tasmota template for IoTbase NANO + Waveshare ESP32-S3-NANO](https://github.com/makethingshappy/IoThome/blob/main/Tasmota_Templates/IoTbase_Nano.md#iotextra-relay)

![Home Assistant](https://img.shields.io/badge/Home%20Assistant-0d7ab5)
- [IoTextra Relay ESPHome config for IoTsmart ESP32-S3](https://github.com/makethingshappy/MTH-for-ESPHome/blob/main/Configs/IoTsmart_ESP32-S3/iotextra-relay-v3-02-iotsmart-esp32s3-v2-01-gpio.yaml)
- [IoTextra Relay ESPHome config for IoTsmart XIAO + XIAO ESP32-S3](https://github.com/makethingshappy/MTH-for-ESPHome/blob/main/Configs/IoTsmart_XIAO_XIAO-ESP32-S3/iotextra-relay-v3-02-iotsmart-xiao-v2-01-xiao-esp32s3-gpio.yaml)
- [IoTextra Relay ESPHome config for IoTbase PICO v.3.05 + Raspberry Pi Pico W](https://github.com/makethingshappy/MTH-for-ESPHome/blob/main/Configs/IoTbase_PICO_Raspberry-Pi-Pico-W/iotextra-relay-v3-02-iotbase-pico-v3-05-pico-w-gpio.yaml)
- [IoTextra Relay ESPHome config for IoTbase PICO v.3.06 + Raspberry Pi Pico W](https://github.com/makethingshappy/MTH-for-ESPHome/blob/main/Configs/IoTbase_PICO_Raspberry-Pi-Pico-W/iotextra-relay-v3-02-iotbase-pico-v3-06-pico-w-gpio.yaml)
- [IoTextra Relay ESPHome config for IoTbase PICO v.3.05 + Raspberry Pi Pico 2 W](https://github.com/makethingshappy/MTH-for-ESPHome/blob/main/Configs/IoTbase_PICO_Raspberry-Pi-Pico-2-W/iotextra-relay-v3-02-iotbase-pico-v3-05-pico2-w-gpio.yaml)
- [IoTextra Relay ESPHome config for IoTbase PICO v.3.06 + Raspberry Pi Pico 2 W](https://github.com/makethingshappy/MTH-for-ESPHome/blob/main/Configs/IoTbase_PICO_Raspberry-Pi-Pico-2-W/iotextra-relay-v3-02-iotbase-pico-v3-06-pico2-w-gpio.yaml)
- [IoTextra Relay ESPHome config for IoTbase NANO + Waveshare ESP32-S3-NANO](https://github.com/makethingshappy/MTH-for-ESPHome/blob/main/Configs/IoTbase_NANO_Waveshare-ESP32-S3-NANO/iotextra-relay-v3-02-iotbase-nano-v3-06-ws-esp32s3-nano-gpio.yaml)
<!-- SOFTWARE_END -->

<!-- SYNERGY_START -->
## Hardware Synergy

🔌 **Standalone:** Connect via the HOST connector cable from any host microcontroller: SPST relay control (AP0–AP3), the latching-driver enable signal (AP5) and the 5V supply are provided through HOST. Latching relays are controlled via the I²C bus (Qwiic connectors or SDA / SCL pins) using the onboard I/O expander.

🧠 **Smart:** An IoTsmart module is inserted into the HOST connector. Relay control, the latching-driver enable signal and the 5V module supply are provided through HOST, powered from the IoTsmart module.<br>
*Exception: SKU 040201302201, 040201302101 can be installed only with a spacer (Height Extender) or via a cable connection.*

🏗 **Mezzanine:** The module is installed into an IoTbase carrier board. Relay control, the latching-driver enable signal and the 5V module supply are provided through HOST.<br>
*Exception: SKU 040201302201, 040201302101 can be installed only with a spacer (Height Extender) or via a cable connection.*
<!-- SYNERGY_END -->

![latching](latching.svg)

## SKU

See [SKU.md](SKU.md)

## Version history

| Version | Notes |
|---|---|
| 3.02 | Initial GitHub release |
