# 8x DI - IoTextra Input

8-channel digital input module · individual channel isolation · 3750 Vrms · TVS protection

Max input voltage 36 VDC · GPIO and/or I²C modes · HOST and Qwiic connectors · 47×56 mm · 5 VDC supply

Works with Raspberry Pi, Raspberry Pi Pico / Pico 2 (RP2040 / RP2350) and ESP32

DIN-rail mounting: A 3D-printable DIN-rail mounting tray is available, <a href="https://www.printables.com/model/1802141-din-rail-mount-for-make-things-happy-iotextra">view on Printables</a>

IoTextra Input is an 8-channel digital input module for DC field signals up to 36 VDC. Inputs are polarity-independent; every channel is individually isolated by an optocoupler with 3750 Vrms dielectric strength and protected by a TVS diode. Input states are read directly via AP0–AP7 on the HOST-P connector, over I²C through the onboard TCA9534 (or compatible) I/O expander, or both at once; up to 16 modules share one I²C bus, with the address set by a DIP switch. The board has a status LED per channel, 5 V supply, a HOST-P10 or HOST-P12 connector and two Qwiic connectors.

Part of the <a href="https://makethingshappy.io/collections/iotextra">IoTextra series</a>, which serves as a fundamental building block of our ecosystem and embodies the <a href="https://makethingshappy.io/pages/platform-philosophy-from-prototype-to-industrial-series">Make Things Happy Philosophy</a>. It is engineered to bridge the gap between rapid prototyping and industrial-grade reliability.

Compatible with IoTsmart and IoTbase · <a href="https://github.com/makethingshappy/iotextra-digital/tree/main/Input">Open Hardware</a>

Hardware license: <a href="https://github.com/makethingshappy/iotextra-digital/blob/main/LICENSE_HARDWARE.md">CC BY-SA 4.0</a>
