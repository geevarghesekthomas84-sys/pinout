<div align="center">

# Pinout

### Learn 64 boards and hardware tools in interactive 3D, from your first Arduino to radios, debug probes and CAN bus tools. Then wire them up on a 3D workbench and press Run.

<a href="https://pinout.itgg.space"><img src="https://img.shields.io/badge/%E2%96%B6%20Open%20Pinout-pinout.itgg.space-33c3e3?style=for-the-badge" alt="Open Pinout at pinout.itgg.space"></a>

<img src="https://img.shields.io/badge/devices-64-1b1d21?style=flat-square" alt="64 devices">
<img src="https://img.shields.io/badge/categories-9-1b1d21?style=flat-square" alt="9 categories">
<img src="https://img.shields.io/badge/workbench%20missions-18-1b1d21?style=flat-square" alt="18 workbench missions">
<img src="https://img.shields.io/badge/three.js-WebGL-000000?style=flat-square&logo=threedotjs&logoColor=white" alt="three.js">
<img src="https://img.shields.io/badge/install-nothing-2e8b57?style=flat-square" alt="Nothing to install">

<br><br>

<img src="images/hero.jpg" alt="Pinout home page: the ESP32 DevKit V1 in 3D with its parts labelled" width="100%">

</div>

> [!NOTE]
> **Project showcase.** This repository holds screenshots and information only. The site's source code is not published here.
> Pinout is an unofficial educational project. Product names and trademarks belong to their owners, and no maker on the site has sponsored or endorsed it.

<p align="center">
  <a href="#-the-idea">The idea</a> ·
  <a href="#-screenshots">Screenshots</a> ·
  <a href="#-how-it-works">How it works</a> ·
  <a href="#-all-64-devices">All devices</a> ·
  <a href="#-workbench-missions">Missions</a> ·
  <a href="#-under-the-hood">Under the hood</a>
</p>

## ✦ The idea

Datasheets and product photos don't show you where the chip is, which pin does what, or what is under the lid. Pinout puts every device in front of you as a 3D model you can turn, take apart and read like a map. Each main chip, connector and pin is labelled and explained in plain language.

When you know the parts, you move to the **workbench**. You put boards and modules on a 3D bench, wire them pin to pin, and press **Run** to watch the circuit work: LEDs light, servos turn, screens draw and the serial monitor prints what the code would print.

The site starts with learning boards (Arduino, ESP32, Raspberry Pi) and goes on to the tools hardware and security people use: software-defined radios, RFID tools, Wi-Fi adapters, flash programmers, debug probes, fault-injection kits, logic analyzers and CAN bus interfaces. Every security category comes with a "use responsibly" note: these tools are for learning and for testing equipment you own or may test.

<table>
<tr>
<td width="50%" valign="top">

**🧊 Every device in 3D**<br>
64 devices modelled at real dimensions, with their chips, connectors, headers, antennas and cases. Turn them, zoom in, switch between the 3/4, top, bottom and front views, and hover a pin to see its name and job.

</td>
<td width="50%" valign="top">

**🔩 Assemble it, open it**<br>
Bare boards can be assembled part by part, so you see how the board is put together. Cased devices open: the lid lifts off and shows the board inside.

</td>
</tr>
<tr>
<td valign="top">

**📖 A page for each device**<br>
What it is and who it is for, the key specs, what each part does, its pins, what to watch out for, what people use it for, a first-session example, and a few facts.

</td>
<td valign="top">

**⚖️ Find and compare**<br>
A finder sorts every device by ease, speed, memory, pins or price, with filters such as Wi-Fi, Bluetooth, 5 V logic or under $10. Each category shows its own columns. Pick two or three devices to compare them side by side.

</td>
</tr>
<tr>
<td valign="top">

**🔌 A 3D workbench**<br>
Place boards, sensors, displays, motors and radio modules, then click one pin and then another to wire them. The bench warns you when a 5 V pin meets a 3.3 V one. Press Run to watch the circuit work.

</td>
<td valign="top">

**🎯 18 guided missions**<br>
Each mission covers what you'll learn, the wiring with the reason for every wire, the code, and the serial output, from blinking an LED to dumping a flash chip and sniffing a CAN bus.

</td>
</tr>
</table>

## 📸 Screenshots

<p align="center"><img src="images/categories.jpg" alt="Pick a category: Boards & computers, Radio & SDR, Wi-Fi & Bluetooth" width="100%"></p>
<p align="center"><b>Pick a category</b>: nine groups, from boards and computers to automotive CAN tools.</p>

<table>
<tr>
<td width="50%"><img src="images/hackrf.jpg" alt="HackRF One device page with its parts labelled"></td>
<td width="50%"><img src="images/proxmark3.jpg" alt="Proxmark3 RDV4 device page"></td>
</tr>
<tr>
<td><b>HackRF One</b>: a software-defined radio, with its RF chain labelled part by part.</td>
<td><b>Proxmark3 RDV4</b>: the reference RFID research tool, with its antenna coils.</td>
</tr>
<tr>
<td><img src="images/buspirate.jpg" alt="Bus Pirate 5 device page"></td>
<td><img src="images/oscilloscope.jpg" alt="Bench oscilloscope device page"></td>
</tr>
<tr>
<td><b>Bus Pirate 5</b>: its live pin screen shows what each IO pin is doing.</td>
<td><b>Bench oscilloscope</b>: a generic scope with a lit screen, knobs and BNC inputs.</td>
</tr>
</table>

<table>
<tr>
<td width="33%"><img src="images/husky-open.jpg" alt="ChipWhisperer-Husky with its lid lifted"></td>
<td width="33%"><img src="images/canedge2-open.jpg" alt="CANedge2 with its lid lifted"></td>
<td width="33%"><img src="images/cantact-pro-open.jpg" alt="CANtact Pro with its lid lifted"></td>
</tr>
<tr>
<td colspan="3" align="center"><b>Open it</b>: cased devices lift their lids so you can see the board inside (ChipWhisperer-Husky, CANedge2, CANtact Pro).</td>
</tr>
</table>

<table>
<tr>
<td width="50%"><img src="images/compare.jpg" alt="The finder showing the six automotive CAN tools"></td>
<td width="50%"><img src="images/compare-debug.jpg" alt="The finder showing firmware and debug tools"></td>
</tr>
<tr>
<td><b>Find your device</b>: automotive CAN tools with their buses, bit rate, voltage and interface.</td>
<td>The same finder for firmware and debug tools, with columns that suit that category.</td>
</tr>
</table>

<p align="center"><img src="images/workbench-can.jpg" alt="Workbench: an Uno, an MCP2515 module and a CANable on a CAN bus, with candump output" width="100%"></p>
<p align="center"><b>Workbench, Sniff a CAN bus</b>: an Uno sends frames through an MCP2515 module, and a CANable prints them the way Linux <i>candump</i> does.</p>

<table>
<tr>
<td width="50%"><img src="images/workbench-buspirate.jpg" alt="Workbench: Bus Pirate 5 scans the I2C bus and lights every pixel of an OLED"></td>
<td width="50%"><img src="images/workbench-logic.jpg" alt="Workbench: a DSLogic analyzer measures two Uno pins"></td>
</tr>
<tr>
<td><b>Talk I²C with the Bus Pirate</b>: scan the bus, find the OLED at 0x3C and light every pixel with three raw bytes.</td>
<td><b>Watch pins on a logic analyzer</b>: a DSLogic measures the period and frequency of two Uno pins.</td>
</tr>
<tr>
<td colspan="2"><img src="images/missions.jpg" alt="The missions menu with 18 guided missions"></td>
</tr>
<tr>
<td colspan="2" align="center"><b>Missions</b>: 18 guided builds, from Beginner to Advanced.</td>
</tr>
</table>

<table>
<tr>
<td width="30%" align="center"><img src="images/phone.jpg" alt="Pinout on a phone: the HackRF One page" width="260"></td>
<td width="70%" valign="middle">

### 📱 On a phone

Every page works on a phone. The text and the 3D model stack in one column, and you turn the model with a finger.

</td>
</tr>
</table>

## 🧭 How it works

1. **Pick a device**, from the home page, a category or the Boards menu.
2. **Explore it in 3D.** Turn it, change the view, hover a pin, and click a part to read what it does. Press **Assemble it** to watch a bare board come together, or **Open it** to lift a case's lid.
3. **Read the page.** Specs, parts, pins, cautions, uses, a first-session example and facts, with a "use responsibly" note on security tools.
4. **Compare.** Use the finder to sort and filter all 64, then pick two or three for a side-by-side view.
5. **Build on the workbench.** Choose a mission or a free build, place the parts, wire pin to pin (or press *Wire it for me*), and press **Run**. The Steps, Code and Serial tabs show what you're building, the program, and what it prints.

## 🗂️ All 64 devices

Each link opens the device's page.

<details>
<summary><b>Boards & computers</b> · 9 devices</summary>

| Device | Made by | Level |
|---|---|---|
| [Arduino Uno R3](https://pinout.itgg.space/uno.html) | Arduino | Beginner |
| [Arduino Nano](https://pinout.itgg.space/nano.html) | Arduino | Beginner |
| [Arduino Mega 2560 R3](https://pinout.itgg.space/mega.html) | Arduino | Intermediate |
| [ESP32 DevKit V1](https://pinout.itgg.space/esp32.html) | DOIT · Espressif chip | Intermediate |
| [NodeMCU (ESP8266)](https://pinout.itgg.space/nodemcu.html) | NodeMCU / Amica | Intermediate |
| [Raspberry Pi Pico](https://pinout.itgg.space/pico.html) | Raspberry Pi | Beginner |
| [STM32 Blue Pill](https://pinout.itgg.space/bluepill.html) | Generic (STM32F103C8T6 board) | Intermediate |
| [Raspberry Pi 4 Model B](https://pinout.itgg.space/rpi4.html) | Raspberry Pi | Intermediate |
| [Raspberry Pi 5](https://pinout.itgg.space/pi5.html) | Raspberry Pi | Intermediate |

</details>

<details>
<summary><b>Radio & SDR</b> · 9 devices</summary>

| Device | Made by | Level |
|---|---|---|
| [HackRF One](https://pinout.itgg.space/hackrf.html) | Great Scott Gadgets | Advanced |
| [PortaPack H4M](https://pinout.itgg.space/portapack.html) | OpenSourceSDRLab | Advanced |
| [RTL-SDR Blog V4](https://pinout.itgg.space/rtlsdr.html) | RTL-SDR Blog | Beginner |
| [LimeSDR Mini 2.0](https://pinout.itgg.space/limesdr-mini.html) | Lime Microsystems | Advanced |
| [bladeRF 2.0 micro](https://pinout.itgg.space/bladerf.html) | Nuand | Advanced |
| [USRP B210](https://pinout.itgg.space/usrp-b210.html) | Ettus Research (NI) | Expert |
| [RF Explorer 6G Combo](https://pinout.itgg.space/rf-explorer.html) | RF Explorer / Seeed Studio | Intermediate |
| [CC1101 module](https://pinout.itgg.space/cc1101.html) | Generic module, TI CC1101 chip | Intermediate |
| [Crazyradio PA](https://pinout.itgg.space/crazyradio.html) | Bitcraze | Intermediate |

</details>

<details>
<summary><b>Wi-Fi & Bluetooth</b> · 9 devices</summary>

| Device | Made by | Level |
|---|---|---|
| [WiFi Pineapple Mark VII](https://pinout.itgg.space/pineapple.html) | Hak5 | Advanced |
| [ESP32 Marauder](https://pinout.itgg.space/marauder.html) | JustCallMeKoko (open source) | Intermediate |
| [Ubertooth One](https://pinout.itgg.space/ubertooth.html) | Great Scott Gadgets | Advanced |
| [ALFA AWUS036ACH](https://pinout.itgg.space/alfa-ach.html) | ALFA Network | Intermediate |
| [ALFA AWUS036ACM](https://pinout.itgg.space/alfa-acm.html) | ALFA Network | Intermediate |
| [ALFA AWUS036AXML](https://pinout.itgg.space/alfa-axml.html) | ALFA Network | Intermediate |
| [nRF52840 Dongle](https://pinout.itgg.space/nrf-dongle.html) | Nordic Semiconductor | Intermediate |
| [YARD Stick One](https://pinout.itgg.space/yardstick.html) | Great Scott Gadgets | Advanced |
| [WiFi Nugget](https://pinout.itgg.space/nugget.html) | HakCat | Beginner |

</details>

<details>
<summary><b>RFID & NFC</b> · 7 devices</summary>

| Device | Made by | Level |
|---|---|---|
| [Proxmark3 RDV4](https://pinout.itgg.space/proxmark3.html) | Proxmark community (RRG) | Advanced |
| [Proxmark3 Easy](https://pinout.itgg.space/proxmark-easy.html) | Generic (community design) | Advanced |
| [Chameleon Ultra](https://pinout.itgg.space/chameleon-ultra.html) | RfidResearchGroup | Advanced |
| [Chameleon Tiny](https://pinout.itgg.space/chameleon-tiny.html) | RfidResearchGroup | Intermediate |
| [ACR122U NFC reader](https://pinout.itgg.space/acr122u.html) | Advanced Card Systems (ACS) | Intermediate |
| [PN532 NFC module](https://pinout.itgg.space/pn532.html) | Elechouse-style module, NXP PN532 chip | Beginner |
| [RFID-RC522 module](https://pinout.itgg.space/rc522.html) | Generic module, NXP MFRC522 chip | Beginner |

</details>

<details>
<summary><b>Firmware & debug</b> · 14 devices</summary>

| Device | Made by | Level |
|---|---|---|
| [Bus Pirate 5](https://pinout.itgg.space/buspirate.html) | Where Labs | Intermediate |
| [GreatFET One](https://pinout.itgg.space/greatfet.html) | Great Scott Gadgets | Advanced |
| [Cynthion](https://pinout.itgg.space/cynthion.html) | Great Scott Gadgets | Advanced |
| [CH341A programmer](https://pinout.itgg.space/ch341a.html) | Generic, WCH CH341A chip | Intermediate |
| [XGecu T48](https://pinout.itgg.space/t48.html) | XGecu | Intermediate |
| [XGecu T56](https://pinout.itgg.space/t56.html) | XGecu | Advanced |
| [JTAGulator](https://pinout.itgg.space/jtagulator.html) | Grand Idea Studio (Joe Grand), sold by Parallax | Advanced |
| [SEGGER J-Link](https://pinout.itgg.space/jlink.html) | SEGGER | Advanced |
| [STLINK-V3MINIE](https://pinout.itgg.space/stlink-v3.html) | STMicroelectronics | Intermediate |
| [Tigard](https://pinout.itgg.space/tigard.html) | SecuringHardware.com | Intermediate |
| [Adafruit FT232H](https://pinout.itgg.space/ft232h.html) | Adafruit (FTDI FT232H chip) | Intermediate |
| [Shikra](https://pinout.itgg.space/shikra.html) | Xipiter | Intermediate |
| [Glasgow Interface Explorer](https://pinout.itgg.space/glasgow.html) | 1BitSquared / Glasgow project | Advanced |
| [FlashcatUSB Mach¹](https://pinout.itgg.space/flashcat.html) | Embedded Computers | Intermediate |

</details>

<details>
<summary><b>Side-channel & fault injection</b> · 5 devices</summary>

| Device | Made by | Level |
|---|---|---|
| [ChipWhisperer-Nano](https://pinout.itgg.space/cw-nano.html) | NewAE Technology | Intermediate |
| [ChipWhisperer-Lite](https://pinout.itgg.space/cw-lite.html) | NewAE Technology | Advanced |
| [ChipWhisperer-Husky](https://pinout.itgg.space/cw-husky.html) | NewAE Technology | Advanced |
| [ChipSHOUTER](https://pinout.itgg.space/chipshouter.html) | NewAE Technology | Expert |
| [PicoEMP](https://pinout.itgg.space/picoemp.html) | NewAE / Colin O’Flynn (open source) | Advanced |

</details>

<details>
<summary><b>Measurement</b> · 3 devices</summary>

| Device | Made by | Level |
|---|---|---|
| [Saleae Logic Pro 16](https://pinout.itgg.space/saleae-pro16.html) | Saleae | Intermediate |
| [DSLogic Plus](https://pinout.itgg.space/dslogic.html) | DreamSourceLab | Beginner |
| [Bench oscilloscope](https://pinout.itgg.space/scope.html) | Generic (typical 100 MHz, 4-channel) | Beginner |

</details>

<details>
<summary><b>Automotive (CAN)</b> · 6 devices</summary>

| Device | Made by | Level |
|---|---|---|
| [CANable 2.0](https://pinout.itgg.space/canable.html) | Protofusion (open source) | Beginner |
| [CANtact](https://pinout.itgg.space/cantact.html) | Eric Evenchick (open source) | Beginner |
| [CANtact Pro](https://pinout.itgg.space/cantact-pro.html) | Linklayer Labs | Intermediate |
| [USBtin](https://pinout.itgg.space/usbtin.html) | Thomas Fischl (fischl.de) | Beginner |
| [CANedge2](https://pinout.itgg.space/canedge2.html) | CSS Electronics | Intermediate |
| [ValueCAN 4-2](https://pinout.itgg.space/valuecan.html) | Intrepid Control Systems | Advanced |

</details>

<details>
<summary><b>Pocket gadgets</b> · 2 devices</summary>

| Device | Made by | Level |
|---|---|---|
| [M5StickC Plus2](https://pinout.itgg.space/m5stickc.html) | M5Stack | Beginner |
| [M5Stack Cardputer](https://pinout.itgg.space/cardputer.html) | M5Stack | Beginner |

</details>

<p align="center"><img src="images/devices.jpg" alt="Thumbnails of all 64 devices, grouped by category" width="100%"></p>

## 🎯 Workbench missions

Each link opens the mission on the workbench.

| # | Mission | Level | What you do |
|:-:|---|---|---|
| 1 | [Hello, LED](https://pinout.itgg.space/workbench.html?mission=blink) | Beginner · 3 min | Make an LED blink with an Arduino Uno. |
| 2 | [Push to light](https://pinout.itgg.space/workbench.html?mission=button-led) | Beginner · 4 min | Hold a button and an Arduino Nano switches an LED on. |
| 3 | [Knob dimmer](https://pinout.itgg.space/workbench.html?mission=dimmer) | Beginner · 5 min | Turn a knob to set how bright an LED glows. |
| 4 | [Servo follows the knob](https://pinout.itgg.space/workbench.html?mission=servo-knob) | Beginner · 5 min | Steer a servo arm by turning a potentiometer. |
| 5 | [Parking sensor](https://pinout.itgg.space/workbench.html?mission=parking-sensor) | Intermediate · 6 min | Beep faster and faster as an object gets closer. |
| 6 | [Night light on 3.3 V](https://pinout.itgg.space/workbench.html?mission=light-meter) | Intermediate · 6 min | Measure light with an STM32 Blue Pill and switch a lamp on when it gets dark. |
| 7 | [Two boards talking](https://pinout.itgg.space/workbench.html?mission=uart-link) | Intermediate · 8 min | Press a button on an Uno and light an LED on a Nano — over a serial link. |
| 8 | [5 V meets 3.3 V](https://pinout.itgg.space/workbench.html?mission=level-shift) | Intermediate · 10 min | Let a 5 V Uno command a 3.3 V ESP32 safely, through a level shifter. |
| 9 | [Pico weather screen](https://pinout.itgg.space/workbench.html?mission=i2c-display) | Intermediate · 8 min | Show live temperature and humidity on an OLED with a Raspberry Pi Pico. |
| 10 | [Wi-Fi weather node](https://pinout.itgg.space/workbench.html?mission=wifi-node) | Advanced · 10 min | Build an IoT node: a NodeMCU reads the climate, shows it as a colour and "posts" it over Wi-Fi. |
| 11 | [Robot: brain and muscle](https://pinout.itgg.space/workbench.html?mission=robot-brain) | Advanced · 15 min | A Raspberry Pi 4 sends drive commands to an Arduino Mega, which runs two motors through an L298N. |
| 12 | [Read an RFID card](https://pinout.itgg.space/workbench.html?mission=rfid-reader) | Intermediate · 8 min | Wire an RC522 reader to an ESP32 over SPI and print the ID of a card. |
| 13 | [Sub-GHz hello](https://pinout.itgg.space/workbench.html?mission=subghz-hello) | Intermediate · 10 min | Wire a CC1101 radio to an ESP32, send "hello" packets on 433.92 MHz and watch them arrive on a HackRF. |
| 14 | [Screw on the right antenna](https://pinout.itgg.space/workbench.html?mission=right-antenna) | Beginner · 5 min | Listen to a 433 MHz doorbell with the HackRF and pick the better antenna for the job: ANT500 or ANT700. |
| 15 | [Dump a flash chip](https://pinout.itgg.space/workbench.html?mission=dump-flash) | Intermediate · 10 min | Wire a CH341A programmer to an 8 MB SPI flash chip and make a verified backup of it with flashrom. |
| 16 | [Watch pins on a logic analyzer](https://pinout.itgg.space/workbench.html?mission=logic-analyzer) | Beginner · 8 min | Connect a DSLogic logic analyzer to two Uno pins and measure how fast each one toggles. |
| 17 | [Sniff a CAN bus](https://pinout.itgg.space/workbench.html?mission=can-sniff) | Intermediate · 12 min | Build a two-node CAN bus on the bench: an Uno sends frames through an MCP2515 module, and a CANable shows them on the computer. |
| 18 | [Talk I²C with the Bus Pirate](https://pinout.itgg.space/workbench.html?mission=buspirate-i2c) | Beginner · 8 min | Wire a Bus Pirate 5 to an OLED display, find it with an I²C scan and switch it on by typing raw bytes, without writing any firmware. |

## 🔧 Under the hood

| | |
|---|---|
| **3D models** | Every device is built in the browser from part builders: chips, connectors, headers, crystals, antennas, screens and cases, at real dimensions with their pins in the right places. Each part is tagged, so it can be labelled, explained and highlighted. |
| **Rendering** | three.js and WebGL with real-time lighting and soft shadows. Device pages load each model only when it is needed. |
| **Pages** | Static pages, one per device, generated from the device data. Nothing to install and no account. |
| **Workbench** | A small circuit simulator. It knows each pin's name, job and logic level, checks every wire against the mission, warns about 5 V on 3.3 V pins, and runs the mission's program so the parts react and the serial monitor fills up. |
| **Accuracy** | Specs come from the makers' own pages and datasheets. Where a detail could not be confirmed, such as a board colour or an inner layout, the model is a close approximation. |

## ℹ️ About

Made by **Geevarghese K Thomas**, alongside the [ESP32 Workshop](https://esp32.itgg.space), the [Flipper Zero Workshop](https://flipper.itgg.space) and the [Pi 5 Workshop](https://rpi5.itgg.space).

- **Live site:** [pinout.itgg.space](https://pinout.itgg.space)
- **Source code:** not published. This repository holds screenshots and information only.
- **Use responsibly:** the security tools on the site are for learning and for testing equipment you own or have written permission to test.

<sub>The screenshots and text in this repository are © Geevarghese K Thomas, all rights reserved. All product names, logos and brands belong to their owners; Pinout is not affiliated with or endorsed by any of them.</sub>
