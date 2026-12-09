# 8x MOSFET-SOP8 - IoTextra MOSFET2

8-channel N-channel MOSFET switch module · galvanic isolation · PWM capable · 30 V / 9 A, 60 V / 7 A or 90 V / 6 A MOSFET options

GPIO and/or I²C modes · HOST and Qwiic connectors · 47×56 mm · 5 VDC supply

Works with Raspberry Pi, Raspberry Pi Pico / Pico 2 (RP2040 / RP2350) and ESP32

DIN-rail mounting: A 3D-printable DIN-rail mounting tray is available, <a href="https://www.printables.com/model/1802141-din-rail-mount-for-make-things-happy-iotextra">view on Printables</a>

IoTextra MOSFET2 provides eight independent N-channel MOSFET switch channels for high-speed, high-current DC load switching: PWM motor control, solenoid valves, LED dimming and industrial automation. The channels form two 4-channel groups, each driven through its own 4-channel optocoupler, and the gate drive side is powered by an isolated DC-DC converter. The standard build uses one converter shared by both groups; an option with two converters, one per group, also isolates the groups from each other. Channels are controlled directly via AP0–AP7 on the HOST-P connector, over I²C through the onboard TCA9534 (or compatible) I/O expander, or both at once; up to 16 modules share one I²C bus.

Part of the <a href="https://makethingshappy.io/collections/iotextra">IoTextra series</a>, which serves as a fundamental building block of our ecosystem and embodies the <a href="https://makethingshappy.io/pages/platform-philosophy-from-prototype-to-industrial-series">Make Things Happy Philosophy</a>. It is engineered to bridge the gap between rapid prototyping and industrial-grade reliability.

Compatible with IoTsmart and IoTbase · <a href="https://github.com/makethingshappy/iotextra-digital/tree/main/MOSFET2">Open Hardware</a>

Hardware license: <a href="https://github.com/makethingshappy/iotextra-digital/blob/main/LICENSE_HARDWARE.md">CC BY-SA 4.0</a>
