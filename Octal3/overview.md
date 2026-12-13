# 4x DI + 4x Latching-DPDT - IoTextra Octal3

4 isolated digital inputs · 4 latching DPDT relays · galvanic isolation · 3750 VRMS

Inputs up to 36 VDC via GPIO · relay contacts max 250 VAC / 220 VDC, max 2 A, max 60 W / 125 VA · relay control via I²C → TCA9534A → DRV8837C

Works with Raspberry Pi, Raspberry Pi Pico / Pico 2 (RP2040 / RP2350) and ESP32

DIN-rail mounting: A 3D-printable DIN-rail mounting tray is available, <a href="https://www.printables.com/model/1802141-din-rail-mount-for-make-things-happy-iotextra">view on Printables</a>

IoTextra Octal3 is an 8-channel module with 4 isolated digital inputs and 4 bistable (latching) DPDT relays (KEMET EC2-5SNU or compatible; max switching voltage 250 VAC / 220 VDC, max switching current 2 A, max switching power 60 W / 125 VA). Inputs accept up to 36 VDC, are isolated with 3750 Vrms dielectric strength and are read directly via AP0–AP3 on the HOST connector. Relays are switched by a short polarity-reversing pulse from TI DRV8837C H-bridge drivers and hold their position without coil power, so a reboot or power loss does not change their state. Relays are controlled over I²C through the onboard TCA9534 (or compatible) I/O expander, with a shared nSLEEP signal (AP5) enabling the drivers; up to 16 modules share one I²C bus. Relay state has no hardware readback and is kept in the controller's firmware. The board has status LEDs for inputs and relays, 5 V supply, a HOST connector and two Qwiic connectors.

Part of the <a href="https://makethingshappy.io/collections/iotextra">IoTextra series</a>, which serves as a fundamental building block of our ecosystem and embodies the <a href="https://makethingshappy.io/pages/platform-philosophy-from-prototype-to-industrial-series">Make Things Happy Philosophy</a>. It is engineered to bridge the gap between rapid prototyping and industrial-grade reliability.

Compatible with IoTsmart and IoTbase · <a href="https://github.com/makethingshappy/iotextra-digital/tree/main/Octal3">Open Hardware</a>

Hardware license: <a href="https://github.com/makethingshappy/iotextra-digital/blob/main/LICENSE_HARDWARE.md">CC BY-SA 4.0</a>
