<!-- OVERVIEW_START -->
> **4x SPDT - IoTextra Relay2**
>
> 4-channel SPDT relay module · up to 10 A at 125 VAC, 5 A at 250 VAC / 30 VDC · GPIO and/or I²C modes
>
> Relay options: Panasonic ALQ105 · Omron G5Q-14 · HF33F/005-ZS3 · TE PE014005 · HOST and Qwiic connectors
>
> Works with Raspberry Pi, Raspberry Pi Pico / Pico 2 (RP2040 / RP2350) and ESP32
>
> DIN-rail mounting: A 3D-printable DIN-rail mounting tray is available, <a href="https://www.printables.com/model/1802141-din-rail-mount-for-make-things-happy-iotextra">view on Printables</a>
>
> IoTextra Relay2 is a 4-channel relay output module with SPDT (1 Form C) relays: Panasonic ALQ105, Omron G5Q-14, HF33F/005-ZS3 or TE PE014005, rated (NO contact) for up to 10 A at 125 VAC and 5 A at 250 VAC / 30 VDC, depending on the relay model. Coil-to-contact isolation is 4000 Vrms, with 8000 V surge resistance. Relays are controlled directly via AP0–AP3 on the HOST-P connector, over I²C through the onboard TCA9534 (or compatible) I/O expander, or both at once; up to 16 modules share one I²C bus. The board has a status LED per relay, 5 V supply, a HOST-P10 or HOST-P12 connector and two Qwiic connectors.
>
> Part of the <a href="https://makethingshappy.io/collections/iotextra">IoTextra series</a>, which serves as a fundamental building block of our ecosystem and embodies the <a href="https://makethingshappy.io/pages/platform-philosophy-from-prototype-to-industrial-series">Make Things Happy Philosophy</a>. It is engineered to bridge the gap between rapid prototyping and industrial-grade reliability.
>
> Compatible with IoTsmart and IoTbase · <a href="https://github.com/makethingshappy/iotextra-digital/tree/main/Relay2">Open Hardware</a>
>
> Hardware license: <a href="https://github.com/makethingshappy/iotextra-digital/blob/main/LICENSE_HARDWARE.md">CC BY-SA 4.0</a>
<!-- OVERVIEW_END -->

<!-- docs-sync:badges -->
[![Node-RED](https://img.shields.io/badge/Node--RED-8f0000)](#software) [![MQTT](https://img.shields.io/badge/MQTT-0c447c)](#software) [![Blynk](https://img.shields.io/badge/Blynk-007a4a)](#software) [![Tasmota](https://img.shields.io/badge/Tasmota-d4680a)](#software) [![Home Assistant](https://img.shields.io/badge/Home%20Assistant-0d7ab5)](#software)

<!-- PRODUCT_START -->
## Buy IoTextra Relay2

[IoTextra Relay2 at makethingshappy.io](https://makethingshappy.io/products/iotextra-relay2)
<!-- PRODUCT_END -->

<!-- SYNERGY_START -->
## Hardware Synergy

🔌 **Standalone:** Relay control is available through the HOST connector, or via the I²C bus using the onboard I/O expander.

🧠 **Smart:** An IoTsmart module is inserted into the HOST connector. Relay control and the 5V module supply are provided through HOST, powered from the IoTsmart module.<br>
*Exception: SKU 040202302310, 040202302311 can be installed only with a spacer (Height Extender) or via a cable connection.*

🏗 **Mezzanine:** The module is installed into an IoTbase carrier board. Relay control and the 5V module supply are provided through HOST.<br>
*Exception: SKU 040202302310, 040202302311, 040202302411 can be installed only with a spacer (Height Extender) or via a cable connection.*
<!-- SYNERGY_END -->

<!-- SOFTWARE_START -->
## Software

![Node-RED](https://img.shields.io/badge/Node--RED-8f0000)
- [IoTextra Relay2 Node-RED example flow](https://github.com/makethingshappy/IoTflow/blob/main/Node-RED%20Examples/relay2_board_flow.json)

![MQTT](https://img.shields.io/badge/MQTT-0c447c)
- [IoTextra Relay2 MQTT example (Node-RED flow)](https://github.com/makethingshappy/IoTflow/blob/main/Node-RED%20Examples/relay2_board_flow.json)

![Blynk](https://img.shields.io/badge/Blynk-007a4a)
- [IoTextra Relay2 Node-RED + Blynk example flow](https://github.com/makethingshappy/IoTflow/blob/main/Node-RED%20Examples/relay2_board_flow_with_blynk.json)

![Tasmota](https://img.shields.io/badge/Tasmota-d4680a)
- [IoTextra Relay2 Tasmota template for IoTsmart ESP32-S3](https://github.com/makethingshappy/IoThome/blob/main/Tasmota_Templates/IoTsmart_ESP32-S3.md#iotextra-relay2)
- [IoTextra Relay2 Tasmota template for IoTsmart XIAO + XIAO ESP32-S3](https://github.com/makethingshappy/IoThome/blob/main/Tasmota_Templates/IoTsmart_XIAO_XIAO-ESP32-S3.md#iotextra-relay2)
- [IoTextra Relay2 Tasmota template for IoTbase NANO + Waveshare ESP32-S3-NANO](https://github.com/makethingshappy/IoThome/blob/main/Tasmota_Templates/IoTbase_Nano.md#iotextra-relay2)
- [IoTextra Relay2 Tasmota template for IoTbase Feather + Adafruit ESP32-C6 Feather](https://github.com/makethingshappy/IoThome/blob/main/Tasmota_Templates/IoTbase_Feather.md#iotextra-relay2)

![Home Assistant](https://img.shields.io/badge/Home%20Assistant-0d7ab5)
- [IoTextra Relay2 ESPHome config for IoTsmart ESP32-S3](https://github.com/makethingshappy/MTH-for-ESPHome/blob/main/Configs/IoTsmart_ESP32-S3/iotextra-relay2-v3-02-iotsmart-esp32s3-v2-01-gpio.yaml)
- [IoTextra Relay2 ESPHome config for IoTsmart XIAO + XIAO ESP32-S3](https://github.com/makethingshappy/MTH-for-ESPHome/blob/main/Configs/IoTsmart_XIAO_XIAO-ESP32-S3/iotextra-relay2-v3-02-iotsmart-xiao-v2-01-xiao-esp32s3-gpio.yaml)
- [IoTextra Relay2 ESPHome config for IoTbase PICO v.3.05 + Raspberry Pi Pico W](https://github.com/makethingshappy/MTH-for-ESPHome/blob/main/Configs/IoTbase_PICO_Raspberry-Pi-Pico-W/iotextra-relay2-v3-02-iotbase-pico-v3-05-pico-w-gpio.yaml)
- [IoTextra Relay2 ESPHome config for IoTbase PICO v.3.06 + Raspberry Pi Pico W](https://github.com/makethingshappy/MTH-for-ESPHome/blob/main/Configs/IoTbase_PICO_Raspberry-Pi-Pico-W/iotextra-relay2-v3-02-iotbase-pico-v3-06-pico-w-gpio.yaml)
- [IoTextra Relay2 ESPHome config for IoTbase PICO v.3.05 + Raspberry Pi Pico 2 W](https://github.com/makethingshappy/MTH-for-ESPHome/blob/main/Configs/IoTbase_PICO_Raspberry-Pi-Pico-2-W/iotextra-relay2-v3-02-iotbase-pico-v3-05-pico2-w-gpio.yaml)
- [IoTextra Relay2 ESPHome config for IoTbase PICO v.3.06 + Raspberry Pi Pico 2 W](https://github.com/makethingshappy/MTH-for-ESPHome/blob/main/Configs/IoTbase_PICO_Raspberry-Pi-Pico-2-W/iotextra-relay2-v3-02-iotbase-pico-v3-06-pico2-w-gpio.yaml)
- [IoTextra Relay2 ESPHome config for IoTbase NANO + Waveshare ESP32-S3-NANO](https://github.com/makethingshappy/MTH-for-ESPHome/blob/main/Configs/IoTbase_NANO_Waveshare-ESP32-S3-NANO/iotextra-relay2-v3-02-iotbase-nano-v3-06-ws-esp32s3-nano-gpio.yaml)
<!-- SOFTWARE_END -->

## SKU

See [SKU.md](SKU.md)

## Version history

| Version | Notes |
|---|---|
| 3.02 | Initial GitHub release |
