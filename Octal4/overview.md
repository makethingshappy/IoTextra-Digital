# 4x DI-ISO1211 + 4x SPST - IoTextra Octal4

4 isolated digital inputs · 4 SPST relays · galvanic isolation · 2500 VRMS

Inputs field-configurable 12/18/24/36 VDC per channel via solder jumpers · relay contacts 250 VAC / 30 VDC / 5 A · control via GPIO and/or I²C (TCA9534)

Works with Raspberry Pi, Raspberry Pi Pico / Pico 2 (RP2040 / RP2350) and ESP32

DIN-rail mounting: A 3D-printable DIN-rail mounting tray is available, <a href="https://www.printables.com/model/1802141-din-rail-mount-for-make-things-happy-iotextra">view on Printables</a>

IoTextra Octal4 is an 8-channel module with 4 industrial-grade digital inputs and 4 SPST relays. Inputs use the TI ISO1211D isolated input receiver, which needs no field-side power supply. Each input is polarity-independent, isolated with 2500 Vrms, and its range is set per channel by solder jumpers to one of four standard classes: 12, 18, 24 or 36 VDC. The relays (Panasonic APAN3105 or Hongfa HF49FD) switch 5 A at 250 VAC / 30 VDC. Inputs and relays are handled via AP0–AP7 on the HOST-P12 connector, over I²C through the onboard TCA9534 (or compatible) I/O expander, or both at once; up to 16 modules share one I²C bus. The board has 5 V supply and two Qwiic connectors.

Part of the <a href="https://makethingshappy.io/collections/iotextra">IoTextra series</a>, which serves as a fundamental building block of our ecosystem and embodies the <a href="https://makethingshappy.io/pages/platform-philosophy-from-prototype-to-industrial-series">Make Things Happy Philosophy</a>. It is engineered to bridge the gap between rapid prototyping and industrial-grade reliability.

Compatible with IoTsmart and IoTbase · <a href="https://github.com/makethingshappy/iotextra-digital/tree/main/Octal4">Open Hardware</a>

Hardware license: <a href="https://github.com/makethingshappy/iotextra-digital/blob/main/LICENSE_HARDWARE.md">CC BY-SA 4.0</a>
