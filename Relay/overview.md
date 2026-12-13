# 4x SPST + 4x Latching-DPDT - IoTextra Relay

4 SPST relays · 4 latching DPDT relays · state retained without coil power · LED state indication on all 8 channels

SPST contacts 250 VAC / 30 VDC / 5 A, direct GPIO control · latching contacts max 250 VAC / 220 VDC, max 2 A, max 60 W / 125 VA, control via I²C → TCA9534 → DRV8837C

Works with Raspberry Pi, Raspberry Pi Pico / Pico 2 (RP2040 / RP2350) and ESP32

DIN-rail mounting: A 3D-printable DIN-rail mounting tray is available, <a href="https://www.printables.com/model/1802141-din-rail-mount-for-make-things-happy-iotextra">view on Printables</a>

IoTextra Relay is an 8-channel relay output module with 4 SPST relays and 4 bistable (latching) DPDT relays. The SPST channels are driven directly from the host via lines AP0–AP3, while the latching channels are controlled over I²C through a TCA9534 I/O expander. Latching relays hold their position without coil power and survive a controller reboot or power loss. The second contact group of each latching relay drives an LED that shows its state, so only one contact group is brought out to the terminals. The board has state LEDs for all 8 channels, 5 V supply, a HOST connector, two Qwiic connectors, and 3.5 mm pitch terminal blocks.

Part of the <a href="https://makethingshappy.io/collections/iotextra">IoTextra series</a>, which serves as a fundamental building block of our ecosystem and embodies the <a href="https://makethingshappy.io/pages/platform-philosophy-from-prototype-to-industrial-series">Make Things Happy Philosophy</a>. It is engineered to bridge the gap between rapid prototyping and industrial-grade reliability.

Compatible with IoTsmart and IoTbase · <a href="https://github.com/makethingshappy/iotextra-digital/tree/main/Relay">Open Hardware</a>

Hardware license: <a href="https://github.com/makethingshappy/iotextra-digital/blob/main/LICENSE_HARDWARE.md">CC BY-SA 4.0</a>
