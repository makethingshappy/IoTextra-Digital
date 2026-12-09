# 4x DI + 2x DO-NPN + 2x SPST - IoTextra Octal

4+2+2 I/O module · 4 digital inputs · 2 NPN outputs · 2 SPST relays · galvanic isolation · 3750 VRMS

Inputs up to 36 VDC · outputs up to 48 VDC / 8 A · relay 250 VAC / 5 A · HOST and Qwiic connectors

Works with Raspberry Pi, Raspberry Pi Pico / Pico 2 (RP2040 / RP2350) and ESP32

DIN-rail mounting: A 3D-printable DIN-rail mounting tray is available, <a href="https://www.printables.com/model/1802141-din-rail-mount-for-make-things-happy-iotextra">view on Printables</a>

IoTextra Octal is an 8-channel mixed I/O module that combines 4 digital inputs, 2 NPN transistor outputs and 2 SPST relays. Inputs accept up to 36 VDC, and a change of input state can raise an interrupt on the INT line of the HOST connector. Transistor outputs switch up to 8 A (16 A peak) at up to 48 VDC in low-side or high-side wiring, and the relays switch 5 A at 250 VAC / 30 VDC. All digital channels are individually isolated with 3750 Vrms dielectric strength. Channels are controlled via AP0–AP7 on the HOST-P connector, over I²C through the onboard TCA9534 (or compatible) I/O expander, or both at once. The board has status LEDs for every channel, 5 V supply, a HOST-P10 or HOST-P12 connector and two Qwiic connectors.

Part of the <a href="https://makethingshappy.io/collections/iotextra">IoTextra series</a>, which serves as a fundamental building block of our ecosystem and embodies the <a href="https://makethingshappy.io/pages/platform-philosophy-from-prototype-to-industrial-series">Make Things Happy Philosophy</a>. It is engineered to bridge the gap between rapid prototyping and industrial-grade reliability.

Compatible with IoTsmart and IoTbase · <a href="https://github.com/makethingshappy/iotextra-digital/tree/main/Octal">Open Hardware</a>

Hardware license: <a href="https://github.com/makethingshappy/iotextra-digital/blob/main/LICENSE_HARDWARE.md">CC BY-SA 4.0</a>
