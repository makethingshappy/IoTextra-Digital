# 4x DI + 4x DO-NPN - IoTextra Octal2

8-channel digital I/O module · 4 isolated inputs · 4 outputs · galvanic isolation · GPIO and/or I²C modes

Bipolar and Extended signal modes · HOST and Qwiic connectors · 47×56 mm · 5 VDC supply

Works with Raspberry Pi, Raspberry Pi Pico / Pico 2 (RP2040 / RP2350) and ESP32

DIN-rail mounting: A 3D-printable DIN-rail mounting tray is available, <a href="https://www.printables.com/model/1802141-din-rail-mount-for-make-things-happy-iotextra">view on Printables</a>

IoTextra Octal2 is an 8-channel digital I/O module with 4 digital inputs and 4 NPN transistor outputs. Inputs are polarity-independent and accept up to 36 VDC. Outputs switch up to 8 A (16 A peak) at up to 48 VDC in low-side or high-side wiring. All channels are individually isolated with 3750 Vrms dielectric strength. Inputs and outputs are handled via AP0–AP7 on the HOST-P connector, over I²C through the onboard TCA9534 (or compatible) I/O expander, or both at once; up to 16 modules share one I²C bus. The board has a status LED per channel, 5 V supply, a HOST-P10 or HOST-P12 connector, a PWR connector and two Qwiic connectors.

Part of the <a href="https://makethingshappy.io/collections/iotextra">IoTextra series</a>, which serves as a fundamental building block of our ecosystem and embodies the <a href="https://makethingshappy.io/pages/platform-philosophy-from-prototype-to-industrial-series">Make Things Happy Philosophy</a>. It is engineered to bridge the gap between rapid prototyping and industrial-grade reliability.

Compatible with IoTsmart and IoTbase · <a href="https://github.com/makethingshappy/iotextra-digital/tree/main/Octal2">Open Hardware</a>

Hardware license: <a href="https://github.com/makethingshappy/iotextra-digital/blob/main/LICENSE_HARDWARE.md">CC BY-SA 4.0</a>
