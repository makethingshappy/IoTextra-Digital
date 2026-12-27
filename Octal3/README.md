<!-- OVERVIEW_START -->
> **4x DI + 4x Latching-DPDT - IoTextra Octal3**
>
> 4 isolated digital inputs · 4 latching DPDT relays · galvanic isolation · 3750 VRMS
>
> Inputs up to 36 VDC via GPIO · relay contacts max 250 VAC / 220 VDC, max 2 A, max 60 W / 125 VA · relay control via I²C → TCA9534A → DRV8837C
>
> Works with Raspberry Pi, Raspberry Pi Pico / Pico 2 (RP2040 / RP2350) and ESP32
>
> DIN-rail mounting: A 3D-printable DIN-rail mounting tray is available, <a href="https://www.printables.com/model/1802141-din-rail-mount-for-make-things-happy-iotextra">view on Printables</a>
>
> IoTextra Octal3 is an 8-channel module with 4 isolated digital inputs and 4 bistable (latching) DPDT relays (KEMET EC2-5SNU or compatible; max switching voltage 250 VAC / 220 VDC, max switching current 2 A, max switching power 60 W / 125 VA). Inputs accept up to 36 VDC, are isolated with 3750 Vrms dielectric strength and are read directly via AP0–AP3 on the HOST connector. Relays are switched by a short polarity-reversing pulse from TI DRV8837C H-bridge drivers and hold their position without coil power, so a reboot or power loss does not change their state. Relays are controlled over I²C through the onboard TCA9534 (or compatible) I/O expander, with a shared nSLEEP signal (AP5) enabling the drivers; up to 16 modules share one I²C bus. Relay state has no hardware readback and is kept in the controller's firmware. The board has status LEDs for inputs and relays, 5 V supply, a HOST connector and two Qwiic connectors.
>
> Part of the <a href="https://makethingshappy.io/collections/iotextra">IoTextra series</a>, which serves as a fundamental building block of our ecosystem and embodies the <a href="https://makethingshappy.io/pages/platform-philosophy-from-prototype-to-industrial-series">Make Things Happy Philosophy</a>. It is engineered to bridge the gap between rapid prototyping and industrial-grade reliability.
>
> Compatible with IoTsmart and IoTbase · <a href="https://github.com/makethingshappy/iotextra-digital/tree/main/Octal3">Open Hardware</a>
>
> Hardware license: <a href="https://github.com/makethingshappy/iotextra-digital/blob/main/LICENSE_HARDWARE.md">CC BY-SA 4.0</a>
<!-- OVERVIEW_END -->

<!-- docs-sync:badges -->
[![Node-RED](https://img.shields.io/badge/Node--RED-8f0000)](#software) [![MQTT](https://img.shields.io/badge/MQTT-0c447c)](#software) [![Blynk](https://img.shields.io/badge/Blynk-007a4a)](#software) [![Tasmota](https://img.shields.io/badge/Tasmota-d4680a)](#software) [![Home Assistant](https://img.shields.io/badge/Home%20Assistant-0d7ab5)](#software)

<!-- PRODUCT_START -->
## Buy IoTextra Octal3

[IoTextra Octal3 at makethingshappy.io](https://makethingshappy.io/products/iotextra-octal3)
<!-- PRODUCT_END -->

<!-- SYNERGY_START -->
## Hardware Synergy

🔌 **Standalone:** Input states are read through the HOST connector; relay control is via the I²C bus using the onboard I/O expander.

🧠 **Smart:** An IoTsmart module is inserted into the HOST connector. Input reading, relay control, and the 5V module supply are provided through HOST, powered from the IoTsmart module.<br>
*Exception: SKU 040304302311, 040304302309 can be installed only with a spacer (Height Extender) or via a cable connection.*

🏗 **Mezzanine:** The module is installed into an IoTbase carrier board. Input reading, relay control, and the 5V module supply are provided through HOST.<br>
*Exception: SKU 040304302311, 040304302309 can be installed only with a spacer (Height Extender) or via a cable connection.*
<!-- SYNERGY_END -->

<!-- SOFTWARE_START -->
## Software

![Node-RED](https://img.shields.io/badge/Node--RED-8f0000)
- [IoTextra Octal3 Node-RED example flow](https://github.com/makethingshappy/IoTflow/blob/main/Node-RED%20Examples/octal3_board_flow.json)

![MQTT](https://img.shields.io/badge/MQTT-0c447c)
- [IoTextra Octal3 MQTT example (Node-RED flow)](https://github.com/makethingshappy/IoTflow/blob/main/Node-RED%20Examples/octal3_board_flow.json)

![Blynk](https://img.shields.io/badge/Blynk-007a4a)
- [IoTextra Octal3 Node-RED + Blynk example flow](https://github.com/makethingshappy/IoTflow/blob/main/Node-RED%20Examples/octal3_board_flow_with_blynk.json)

![Tasmota](https://img.shields.io/badge/Tasmota-d4680a)
- [IoTextra Octal3 Tasmota template for IoTsmart ESP32-S3](https://github.com/makethingshappy/IoThome/blob/main/Tasmota_Templates/IoTsmart_ESP32-S3.md#iotextra-octal3)
- [IoTextra Octal3 Tasmota template for IoTsmart XIAO + XIAO ESP32-S3](https://github.com/makethingshappy/IoThome/blob/main/Tasmota_Templates/IoTsmart_XIAO_XIAO-ESP32-S3.md#iotextra-octal3)
- [IoTextra Octal3 Tasmota template for IoTbase NANO + Waveshare ESP32-S3-NANO](https://github.com/makethingshappy/IoThome/blob/main/Tasmota_Templates/IoTbase_Nano.md#iotextra-octal3)

![Home Assistant](https://img.shields.io/badge/Home%20Assistant-0d7ab5)
- [IoTextra Octal3 ESPHome config for IoTsmart ESP32-S3](https://github.com/makethingshappy/MTH-for-ESPHome/blob/main/Configs/IoTsmart_ESP32-S3/iotextra-octal3-v3-02-iotsmart-esp32s3-v2-01-gpio.yaml)
- [IoTextra Octal3 ESPHome config for IoTsmart XIAO + XIAO ESP32-S3](https://github.com/makethingshappy/MTH-for-ESPHome/blob/main/Configs/IoTsmart_XIAO_XIAO-ESP32-S3/iotextra-octal3-v3-02-iotsmart-xiao-v2-01-xiao-esp32s3-gpio.yaml)
- [IoTextra Octal3 ESPHome config for IoTbase PICO v.3.05 + Raspberry Pi Pico W](https://github.com/makethingshappy/MTH-for-ESPHome/blob/main/Configs/IoTbase_PICO_Raspberry-Pi-Pico-W/iotextra-octal3-v3-02-iotbase-pico-v3-05-pico-w-gpio.yaml)
- [IoTextra Octal3 ESPHome config for IoTbase PICO v.3.06 + Raspberry Pi Pico W](https://github.com/makethingshappy/MTH-for-ESPHome/blob/main/Configs/IoTbase_PICO_Raspberry-Pi-Pico-W/iotextra-octal3-v3-02-iotbase-pico-v3-06-pico-w-gpio.yaml)
- [IoTextra Octal3 ESPHome config for IoTbase PICO v.3.05 + Raspberry Pi Pico 2 W](https://github.com/makethingshappy/MTH-for-ESPHome/blob/main/Configs/IoTbase_PICO_Raspberry-Pi-Pico-2-W/iotextra-octal3-v3-02-iotbase-pico-v3-05-pico2-w-gpio.yaml)
- [IoTextra Octal3 ESPHome config for IoTbase PICO v.3.06 + Raspberry Pi Pico 2 W](https://github.com/makethingshappy/MTH-for-ESPHome/blob/main/Configs/IoTbase_PICO_Raspberry-Pi-Pico-2-W/iotextra-octal3-v3-02-iotbase-pico-v3-06-pico2-w-gpio.yaml)
- [IoTextra Octal3 ESPHome config for IoTbase NANO + Waveshare ESP32-S3-NANO](https://github.com/makethingshappy/MTH-for-ESPHome/blob/main/Configs/IoTbase_NANO_Waveshare-ESP32-S3-NANO/iotextra-octal3-v3-02-iotbase-nano-v3-06-ws-esp32s3-nano-gpio.yaml)
<!-- SOFTWARE_END -->

![latching](latching.svg)

## SKU

See [SKU.md](SKU.md)

## Version history

| Version | Notes |
|---|---|
| 3.02 | Initial GitHub release |
