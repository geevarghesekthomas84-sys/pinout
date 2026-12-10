<div align="center">

<a href="https://pinout.itgg.space"><img src="images/banner.jpg" alt="Pinout: learn 64 boards and hardware tools in interactive 3D, then wire them up on a 3D bench and press Run" width="100%"></a>

<br>

<a href="https://pinout.itgg.space"><img src="images/buttons/open.png" alt="Open Pinout at pinout.itgg.space" height="52"></a>

<br>

<b><a href="#features">Features</a></b> &nbsp;·&nbsp; <b><a href="#screenshots">Screenshots</a></b> &nbsp;·&nbsp; <b><a href="#devices">Devices</a></b> &nbsp;·&nbsp; <b><a href="#missions">Missions</a></b> &nbsp;·&nbsp; <b><a href="#how-its-built">How it’s built</a></b> &nbsp;·&nbsp; <b><a href="#author">Author</a></b>

</div>

<br>

Datasheets and product photos don’t show you where the chip is, which pin does what, or what sits under the lid. **Pinout** puts every device in front of you as a 3D model you can turn, take apart and read like a map, with each chip, connector and pin labelled in plain language.

When you know the parts, move to the **workbench**: put boards and modules on a 3D bench, wire them pin to pin and press **Run**. LEDs light, servos turn, screens draw and the serial monitor prints what the code would print.

It starts with learning boards (Arduino, ESP32, Raspberry Pi) and goes on to the tools hardware and security people use: radios, RFID tools, Wi-Fi adapters, flash programmers, debug probes, fault-injection kits, logic analyzers and CAN bus interfaces. It runs in the browser, with nothing to install and no account.

<p align="center"><a href="https://pinout.itgg.space"><img src="images/hero.jpg" alt="Pinout home page: the Arduino Uno R3 in 3D with its USB-B connector and ATmega328P labelled" width="100%"></a></p>

> [!NOTE]
> **This repository is a showcase.** It holds screenshots and information only; the site’s source code is not published. Pinout is an unofficial educational project: product names and trademarks belong to their owners, and no maker has sponsored or endorsed it.

## Features

<table>
<tr>
<td width="33%" valign="top"><img src="images/icons/cube.svg" width="44" height="44" alt=""><br><b>Every device in 3D</b><br>64 devices modelled at real dimensions: chips, connectors, headers, antennas and cases. Turn them, switch between 3/4, top, bottom and front views, and hover a pin to see its name and job.</td>
<td width="33%" valign="top"><img src="images/icons/assemble.svg" width="44" height="44" alt=""><br><b>Assemble it, open it</b><br>Watch a bare board come together part by part, or lift the lid of a cased device to see the board inside.</td>
<td width="33%" valign="top"><img src="images/icons/labels.svg" width="44" height="44" alt=""><br><b>A page for each device</b><br>What it is and who it is for, key specs, what each part does, a full pin table, cautions, real uses, a first session and a few facts.</td>
</tr>
<tr>
<td width="33%" valign="top"><img src="images/icons/search.svg" width="44" height="44" alt=""><br><b>Find and compare</b><br>Sort every device by ease, speed, memory, pins or price, filter by Wi-Fi, Bluetooth, 5 V logic or price, and compare two or three side by side.</td>
<td width="33%" valign="top"><img src="images/icons/wire.svg" width="44" height="44" alt=""><br><b>A 3D workbench</b><br>Place boards, sensors, displays, motors and radio modules, click one pin and then another to wire them, and press Run. It warns you when 5 V meets a 3.3 V pin.</td>
<td width="33%" valign="top"><img src="images/icons/target.svg" width="44" height="44" alt=""><br><b>63 guided missions</b><br>8 learning paths, from blinking an LED to dumping a flash chip, receiving planes and sniffing a CAN bus. Every wire comes with the reason for it.</td>
</tr>
</table>

## Screenshots

### Device pages

<table>
<tr>
<td width="50%"><img src="images/hackrf.jpg" alt="HackRF One device page with its parts labelled"></td>
<td width="50%"><img src="images/proxmark3.jpg" alt="Proxmark3 RDV4 device page"></td>
</tr>
<tr>
<td valign="top"><b>HackRF One</b> · a software-defined radio with its RF chain labelled part by part.</td>
<td valign="top"><b>Proxmark3 RDV4</b> · the reference RFID research tool, with its antenna coils.</td>
</tr>
</table>

<table>
<tr>
<td width="50%"><img src="images/buspirate.jpg" alt="Bus Pirate 5 device page"></td>
<td width="50%"><img src="images/oscilloscope.jpg" alt="Bench oscilloscope device page"></td>
</tr>
<tr>
<td valign="top"><b>Bus Pirate 5</b> · its live pin screen shows what each IO pin is doing.</td>
<td valign="top"><b>Bench oscilloscope</b> · a lit screen, knobs and BNC inputs.</td>
</tr>
</table>

### Open it

<table>
<tr>
<td width="33%"><img src="images/husky-open.jpg" alt="ChipWhisperer-Husky with its lid lifted"></td>
<td width="33%"><img src="images/canedge2-open.jpg" alt="CANedge2 with its lid lifted"></td>
<td width="33%"><img src="images/cantact-pro-open.jpg" alt="CANtact Pro with its lid lifted"></td>
</tr>
<tr><td colspan="3" align="center">Cased devices lift their lids to show the board inside: <b>ChipWhisperer-Husky</b>, <b>CANedge2</b> and <b>CANtact Pro</b>.</td></tr>
</table>

### Find and compare

<p align="center"><img src="images/categories.jpg" alt="Pick a category: Boards and computers, Radio and SDR, Wi-Fi and Bluetooth" width="100%"><br><sub>Nine categories, from boards and computers to automotive CAN tools.</sub></p>

<table>
<tr>
<td width="50%"><img src="images/compare.jpg" alt="The finder showing the automotive CAN tools"></td>
<td width="50%"><img src="images/compare-debug.jpg" alt="The finder showing firmware and debug tools"></td>
</tr>
<tr>
<td valign="top"><b>Automotive CAN tools</b> · buses, bit rate, voltage and interface.</td>
<td valign="top"><b>Firmware and debug tools</b> · each category gets the columns that suit it.</td>
</tr>
</table>

### The workbench

<p align="center"><img src="images/workbench-can.jpg" alt="Workbench: an Uno, an MCP2515 module and a CANable on a CAN bus, with candump output" width="100%"><br><sub><b>Sniff a CAN bus</b> · an Uno sends frames through an MCP2515 module and a CANable prints them the way Linux <i>candump</i> does.</sub></p>

<table>
<tr>
<td width="50%"><img src="images/workbench-buspirate.jpg" alt="Workbench: Bus Pirate 5 scans the I2C bus and lights an OLED"></td>
<td width="50%"><img src="images/workbench-logic.jpg" alt="Workbench: a DSLogic analyzer measures two Uno pins"></td>
</tr>
<tr>
<td valign="top"><b>Talk I²C with the Bus Pirate</b> · scan the bus, find the OLED at 0x3C and light it with three raw bytes.</td>
<td valign="top"><b>Watch pins on a logic analyzer</b> · a DSLogic measures the period and frequency of two Uno pins.</td>
</tr>
</table>

<p align="center"><img src="images/missions.jpg" alt="The missions menu: 63 missions in 8 learning paths, filtered by level, progress and tools" width="100%"><br><sub><b>Missions</b> · 63 guided builds in 8 paths, filtered by level, progress and the tools you own.</sub></p>

<table>
<tr>
<td width="34%" align="center"><img src="images/phone.jpg" alt="Pinout on a phone: the HackRF One page" width="240"></td>
<td valign="middle">

### On a phone

Every page works on a phone. Text and model stack in one column, you turn the model with a finger, and the menu folds into a single list.

</td>
</tr>
</table>

## Devices

64 devices in 9 categories. Each name opens its page on the site.

| Category | Devices |
|---|---|
| **Boards & computers**<br><sub>9 devices</sub> | [Arduino Uno R3](https://pinout.itgg.space/uno.html) · [Arduino Nano](https://pinout.itgg.space/nano.html) · [Arduino Mega 2560 R3](https://pinout.itgg.space/mega.html) · [ESP32 DevKit V1](https://pinout.itgg.space/esp32.html) · [NodeMCU (ESP8266)](https://pinout.itgg.space/nodemcu.html) · [Raspberry Pi Pico](https://pinout.itgg.space/pico.html) · [STM32 Blue Pill](https://pinout.itgg.space/bluepill.html) · [Raspberry Pi 4 Model B](https://pinout.itgg.space/rpi4.html) · [Raspberry Pi 5](https://pinout.itgg.space/pi5.html) |
| **Radio & SDR**<br><sub>9 devices</sub> | [HackRF One](https://pinout.itgg.space/hackrf.html) · [PortaPack H4M](https://pinout.itgg.space/portapack.html) · [RTL-SDR Blog V4](https://pinout.itgg.space/rtlsdr.html) · [LimeSDR Mini 2.0](https://pinout.itgg.space/limesdr-mini.html) · [bladeRF 2.0 micro](https://pinout.itgg.space/bladerf.html) · [USRP B210](https://pinout.itgg.space/usrp-b210.html) · [RF Explorer 6G Combo](https://pinout.itgg.space/rf-explorer.html) · [CC1101 module](https://pinout.itgg.space/cc1101.html) · [Crazyradio PA](https://pinout.itgg.space/crazyradio.html) |
| **Wi-Fi & Bluetooth**<br><sub>9 devices</sub> | [WiFi Pineapple Mark VII](https://pinout.itgg.space/pineapple.html) · [ESP32 Marauder](https://pinout.itgg.space/marauder.html) · [Ubertooth One](https://pinout.itgg.space/ubertooth.html) · [ALFA AWUS036ACH](https://pinout.itgg.space/alfa-ach.html) · [ALFA AWUS036ACM](https://pinout.itgg.space/alfa-acm.html) · [ALFA AWUS036AXML](https://pinout.itgg.space/alfa-axml.html) · [nRF52840 Dongle](https://pinout.itgg.space/nrf-dongle.html) · [YARD Stick One](https://pinout.itgg.space/yardstick.html) · [WiFi Nugget](https://pinout.itgg.space/nugget.html) |
| **RFID & NFC**<br><sub>7 devices</sub> | [Proxmark3 RDV4](https://pinout.itgg.space/proxmark3.html) · [Proxmark3 Easy](https://pinout.itgg.space/proxmark-easy.html) · [Chameleon Ultra](https://pinout.itgg.space/chameleon-ultra.html) · [Chameleon Tiny](https://pinout.itgg.space/chameleon-tiny.html) · [ACR122U NFC reader](https://pinout.itgg.space/acr122u.html) · [PN532 NFC module](https://pinout.itgg.space/pn532.html) · [RFID-RC522 module](https://pinout.itgg.space/rc522.html) |
| **Firmware & debug**<br><sub>14 devices</sub> | [Bus Pirate 5](https://pinout.itgg.space/buspirate.html) · [GreatFET One](https://pinout.itgg.space/greatfet.html) · [Cynthion](https://pinout.itgg.space/cynthion.html) · [CH341A programmer](https://pinout.itgg.space/ch341a.html) · [XGecu T48](https://pinout.itgg.space/t48.html) · [XGecu T56](https://pinout.itgg.space/t56.html) · [JTAGulator](https://pinout.itgg.space/jtagulator.html) · [SEGGER J-Link](https://pinout.itgg.space/jlink.html) · [STLINK-V3MINIE](https://pinout.itgg.space/stlink-v3.html) · [Tigard](https://pinout.itgg.space/tigard.html) · [Adafruit FT232H](https://pinout.itgg.space/ft232h.html) · [Shikra](https://pinout.itgg.space/shikra.html) · [Glasgow Interface Explorer](https://pinout.itgg.space/glasgow.html) · [FlashcatUSB Mach¹](https://pinout.itgg.space/flashcat.html) |
| **Side-channel & fault injection**<br><sub>5 devices</sub> | [ChipWhisperer-Nano](https://pinout.itgg.space/cw-nano.html) · [ChipWhisperer-Lite](https://pinout.itgg.space/cw-lite.html) · [ChipWhisperer-Husky](https://pinout.itgg.space/cw-husky.html) · [ChipSHOUTER](https://pinout.itgg.space/chipshouter.html) · [PicoEMP](https://pinout.itgg.space/picoemp.html) |
| **Measurement**<br><sub>3 devices</sub> | [Saleae Logic Pro 16](https://pinout.itgg.space/saleae-pro16.html) · [DSLogic Plus](https://pinout.itgg.space/dslogic.html) · [Bench oscilloscope](https://pinout.itgg.space/scope.html) |
| **Automotive (CAN)**<br><sub>6 devices</sub> | [CANable 2.0](https://pinout.itgg.space/canable.html) · [CANtact](https://pinout.itgg.space/cantact.html) · [CANtact Pro](https://pinout.itgg.space/cantact-pro.html) · [USBtin](https://pinout.itgg.space/usbtin.html) · [CANedge2](https://pinout.itgg.space/canedge2.html) · [ValueCAN 4-2](https://pinout.itgg.space/valuecan.html) |
| **Pocket gadgets**<br><sub>2 devices</sub> | [M5StickC Plus2](https://pinout.itgg.space/m5stickc.html) · [M5Stack Cardputer](https://pinout.itgg.space/cardputer.html) |

<details>
<summary><b>See all 64 at once</b></summary>

<img src="images/devices.jpg" alt="Thumbnails of all 64 devices, grouped by category" width="100%">

</details>

## Missions

63 guided builds in 8 learning paths. Each mission explains what you’ll learn, gives the wiring with the reason for every wire, the code and the serial output. Open one and it loads straight onto the workbench.

<details>
<summary><b>First circuits</b> &nbsp;·&nbsp; 12 missions &nbsp;—&nbsp; Pins, code and parts: start here if you have never wired a board.</summary>

| Mission | Level | Time | What you do |
|---|---|:-:|---|
| [Hello, LED](https://pinout.itgg.space/workbench.html?mission=blink) | Beginner | 3&nbsp;min | Make an LED blink with an Arduino Uno. |
| [Push to light](https://pinout.itgg.space/workbench.html?mission=button-led) | Beginner | 4&nbsp;min | Hold a button and an Arduino Nano switches an LED on. |
| [Knob dimmer](https://pinout.itgg.space/workbench.html?mission=dimmer) | Beginner | 5&nbsp;min | Turn a knob to set how bright an LED glows. |
| [Servo follows the knob](https://pinout.itgg.space/workbench.html?mission=servo-knob) | Beginner | 5&nbsp;min | Steer a servo arm by turning a potentiometer. |
| [Button and LED on a Raspberry Pi 5](https://pinout.itgg.space/workbench.html?mission=pi5-button) | Beginner | 6&nbsp;min | Light an LED while a button is held, using the Pi 5’s GPIO pins and the gpiozero library. |
| [Parking sensor](https://pinout.itgg.space/workbench.html?mission=parking-sensor) | Intermediate | 6&nbsp;min | Beep faster and faster as an object gets closer. |
| [Pico weather screen](https://pinout.itgg.space/workbench.html?mission=i2c-display) | Intermediate | 8&nbsp;min | Show live temperature and humidity on an OLED with a Raspberry Pi Pico. |
| [Night light on 3.3 V](https://pinout.itgg.space/workbench.html?mission=light-meter) | Intermediate | 6&nbsp;min | Measure light with an STM32 Blue Pill and switch a lamp on when it gets dark. |
| [A pocket spirit level](https://pinout.itgg.space/workbench.html?mission=m5-level) | Beginner | 6&nbsp;min | Turn an M5StickC Plus2 into a spirit level with its built-in motion sensor and screen. |
| [Type on a Cardputer](https://pinout.itgg.space/workbench.html?mission=cardputer-notes) | Beginner | 6&nbsp;min | Write a sketch that shows what you type on the Cardputer’s keyboard, with Backspace and Enter working. |
| [Wi-Fi weather node](https://pinout.itgg.space/workbench.html?mission=wifi-node) | Advanced | 10&nbsp;min | Build an IoT node: a NodeMCU reads the climate, shows it as a colour and "posts" it over Wi-Fi. |
| [Robot: brain and muscle](https://pinout.itgg.space/workbench.html?mission=robot-brain) | Advanced | 15&nbsp;min | A Raspberry Pi 4 sends drive commands to an Arduino Mega, which runs two motors through an L298N. |

</details>

<details>
<summary><b>Talk to chips</b> &nbsp;·&nbsp; 8 missions &nbsp;—&nbsp; Serial, I²C and PWM: see the signals, then drive them from your computer.</summary>

| Mission | Level | Time | What you do |
|---|---|:-:|---|
| [Watch pins on a logic analyzer](https://pinout.itgg.space/workbench.html?mission=logic-analyzer) | Beginner | 8&nbsp;min | Connect a DSLogic logic analyzer to two Uno pins and measure how fast each one toggles. |
| [Decode serial bytes](https://pinout.itgg.space/workbench.html?mission=decode-uart) | Beginner | 8&nbsp;min | Clip a Saleae Logic Pro 16 onto the Uno’s TX pin and let its serial decoder turn the bits into text. |
| [See PWM on an oscilloscope](https://pinout.itgg.space/workbench.html?mission=scope-pwm) | Beginner | 10&nbsp;min | Probe the Uno’s PWM pin with an oscilloscope and watch the duty cycle follow a knob. |
| [Talk I²C with the Bus Pirate](https://pinout.itgg.space/workbench.html?mission=buspirate-i2c) | Beginner | 8&nbsp;min | Wire a Bus Pirate 5 to an OLED display, find it with an I²C scan and switch it on by typing raw bytes, without writing any firmware. |
| [Drive I²C from your computer](https://pinout.itgg.space/workbench.html?mission=ft232h-oled) | Beginner | 8&nbsp;min | Use an FT232H as a USB-to-I²C bridge and write text on an OLED from a Python script, with no microcontroller. |
| [Drive a GreatFET from Python](https://pinout.itgg.space/workbench.html?mission=greatfet-python) | Beginner | 8&nbsp;min | Talk to a GreatFET One from Python: blink its LEDs, then find an OLED on its I²C pins and identify it by address. |
| [Two boards talking](https://pinout.itgg.space/workbench.html?mission=uart-link) | Intermediate | 8&nbsp;min | Press a button on an Uno and light an LED on a Nano — over a serial link. |
| [5 V meets 3.3 V](https://pinout.itgg.space/workbench.html?mission=level-shift) | Intermediate | 10&nbsp;min | Let a 5 V Uno command a 3.3 V ESP32 safely, through a level shifter. |

</details>

<details>
<summary><b>Firmware and debug</b> &nbsp;·&nbsp; 11 missions &nbsp;—&nbsp; Find a board’s serial port, read its flash and step through its code.</summary>

| Mission | Level | Time | What you do |
|---|---|:-:|---|
| [Find a hidden serial port](https://pinout.itgg.space/workbench.html?mission=find-uart) | Advanced | 12&nbsp;min | Use a JTAGulator to work out which pad of an unlabelled header is the serial TX, and at what speed it talks. |
| [Read a boot console](https://pinout.itgg.space/workbench.html?mission=boot-console) | Intermediate | 10&nbsp;min | Connect Tigard’s UART header to the practice board’s serial pads and watch it boot. |
| [A boot console through a Shikra](https://pinout.itgg.space/workbench.html?mission=shikra-console) | Intermediate | 8&nbsp;min | Connect a Shikra to the practice router’s serial header and read its boot messages on your computer. |
| [Dump a flash chip](https://pinout.itgg.space/workbench.html?mission=dump-flash) | Intermediate | 10&nbsp;min | Wire a CH341A programmer to an 8 MB SPI flash chip and make a verified backup of it with flashrom. |
| [Read a flash chip with Glasgow](https://pinout.itgg.space/workbench.html?mission=glasgow-flash) | Intermediate | 10&nbsp;min | Wire the SPI flash module to Glasgow’s PORT A, identify the chip and read all 8 MB into a file. |
| [Back up a flash chip with FlashcatUSB](https://pinout.itgg.space/workbench.html?mission=flashcat-backup) | Intermediate | 8&nbsp;min | Wire the SPI flash module to a FlashcatUSB Mach¹ and save a full backup of the chip. |
| [Read an EEPROM in a ZIF socket](https://pinout.itgg.space/workbench.html?mission=t48-eeprom) | Beginner | 6&nbsp;min | Put a 24C02 EEPROM in the T48’s ZIF socket and read its 256 bytes with minipro. |
| [Spot a fake chip](https://pinout.itgg.space/workbench.html?mission=t56-fake-chip) | Beginner | 6&nbsp;min | Use a XGecu T56 to read the ID of two “identical” memory chips and find the one that is not what its label says. |
| [Flash a Blue Pill over SWD](https://pinout.itgg.space/workbench.html?mission=swd-blink) | Intermediate | 8&nbsp;min | Wire an STLINK-V3MINIE to a Blue Pill’s 4-pin SWD header and flash a blink program with OpenOCD. |
| [Step through code with a J-Link](https://pinout.itgg.space/workbench.html?mission=jlink-debug) | Intermediate | 12&nbsp;min | Wire a SEGGER J-Link to the SWD pads of an nRF52840 Dongle, load a program and stop it at a breakpoint with GDB. |
| [Watch a keyboard say hello over USB](https://pinout.itgg.space/workbench.html?mission=cynthion-usb) | Intermediate | 10&nbsp;min | Put a Cynthion between a computer and your USB keyboard and watch it enumerate in Packetry. |

</details>

<details>
<summary><b>Radio</b> &nbsp;·&nbsp; 9 missions &nbsp;—&nbsp; From the right antenna to receiving planes, remotes and your own doorbell.</summary>

| Mission | Level | Time | What you do |
|---|---|:-:|---|
| [Screw on the right antenna](https://pinout.itgg.space/workbench.html?mission=right-antenna) | Beginner | 5&nbsp;min | Listen to a 433 MHz doorbell with the HackRF and pick the better antenna for the job: ANT500 or ANT700. |
| [FM radio with no computer](https://pinout.itgg.space/workbench.html?mission=portapack-fm) | Beginner | 5&nbsp;min | Tune a PortaPack H4M to an FM broadcast station and listen to it, with the HackRF inside doing the radio work. |
| [Hear planes with an RTL-SDR](https://pinout.itgg.space/workbench.html?mission=adsb) | Beginner | 6&nbsp;min | Receive the position messages aircraft broadcast on 1090 MHz with an RTL-SDR and dump1090. |
| [See your remote on a spectrum](https://pinout.itgg.space/workbench.html?mission=rf-explorer-scan) | Beginner | 6&nbsp;min | Use an RF Explorer 6G Combo to see the burst your own 433 MHz remote sends when you press its button. |
| [A 433 MHz signal meter](https://pinout.itgg.space/workbench.html?mission=cc1101-rssi) | Intermediate | 10&nbsp;min | Wire a CC1101 board to an ESP32 and turn it into a signal-strength meter for 433.92 MHz, to find which of your gadgets is transmitting. |
| [Sub-GHz hello](https://pinout.itgg.space/workbench.html?mission=subghz-hello) | Intermediate | 10&nbsp;min | Wire a CC1101 radio to an ESP32, send "hello" packets on 433.92 MHz and watch them arrive on a HackRF. |
| [Receive your own doorbell](https://pinout.itgg.space/workbench.html?mission=yardstick-doorbell) | Intermediate | 10&nbsp;min | Use a YARD Stick One and RfCat to receive the packets your own wireless doorbell sends at 433.92 MHz. |
| [Three SDRs side by side](https://pinout.itgg.space/workbench.html?mission=sdr-compare) | Intermediate | 8&nbsp;min | Plug in a LimeSDR Mini 2.0, a bladeRF 2.0 micro and a USRP B210, find them all with SoapySDR and compare what each can do. |
| [Find a Crazyflie](https://pinout.itgg.space/workbench.html?mission=crazyradio-scan) | Beginner | 6&nbsp;min | Plug in a Crazyradio PA and use the cflib Python library to find a Crazyflie mini-drone and read its battery level. |

</details>

<details>
<summary><b>Wi-Fi & Bluetooth</b> &nbsp;·&nbsp; 7 missions &nbsp;—&nbsp; Survey and protect your own wireless networks and gadgets.</summary>

| Mission | Level | Time | What you do |
|---|---|:-:|---|
| [Find the quietest Wi-Fi channel](https://pinout.itgg.space/workbench.html?mission=wifi-channel) | Beginner | 6&nbsp;min | Scan for nearby Wi-Fi networks with an ALFA adapter and pick the least crowded channel for your own router. |
| [Wi-Fi on three bands](https://pinout.itgg.space/workbench.html?mission=wifi-bands) | Beginner | 6&nbsp;min | Scan with an ALFA AWUS036ACH and an AWUS036AXML side by side and see what each band, and each adapter, can see. |
| [A Wi-Fi scanner on the Nugget](https://pinout.itgg.space/workbench.html?mission=nugget-scanner) | Beginner | 8&nbsp;min | Program the WiFi Nugget to scan for networks and show them on its little screen. |
| [Map your own wireless space](https://pinout.itgg.space/workbench.html?mission=pineapple-recon) | Intermediate | 10&nbsp;min | Use the WiFi Pineapple Mark VII’s Recon page to see every access point and client around your home or lab, and find the ones you do not recognise. |
| [Detect Wi-Fi deauth attacks](https://pinout.itgg.space/workbench.html?mission=marauder-deauth) | Intermediate | 8&nbsp;min | Use an ESP32 Marauder to watch for deauthentication frames on your own network, the sign of someone knocking devices off it. |
| [Sniff your own Bluetooth LE beacon](https://pinout.itgg.space/workbench.html?mission=ble-sniff) | Intermediate | 10&nbsp;min | Make an ESP32 advertise over Bluetooth LE and capture its packets with an nRF52840 Dongle running nRF Sniffer and Wireshark. |
| [Watch Bluetooth LE adverts](https://pinout.itgg.space/workbench.html?mission=ubertooth-ble) | Intermediate | 8&nbsp;min | Use an Ubertooth One to see the advertising packets your own phone, watch or earbuds send all the time. |

</details>

<details>
<summary><b>RFID & NFC</b> &nbsp;·&nbsp; 6 missions &nbsp;—&nbsp; Read cards, build an allow-list, then see why simple cards can be copied.</summary>

| Mission | Level | Time | What you do |
|---|---|:-:|---|
| [Read an RFID card](https://pinout.itgg.space/workbench.html?mission=rfid-reader) | Intermediate | 8&nbsp;min | Wire an RC522 reader to an ESP32 over SPI and print the ID of a card. |
| [Only my card opens it](https://pinout.itgg.space/workbench.html?mission=rc522-allowlist) | Beginner | 10&nbsp;min | Wire an RC522 board to an Uno and light a green LED only for a card whose number is on your allow-list. |
| [What card is this?](https://pinout.itgg.space/workbench.html?mission=proxmark-identify) | Beginner | 6&nbsp;min | Use a Proxmark3 Easy to find out what kind of RFID card your own badge or key fob is. |
| [Can your fob be copied?](https://pinout.itgg.space/workbench.html?mission=proxmark-fob) | Intermediate | 8&nbsp;min | Check the Proxmark3 RDV4’s antennas, then find out whether your own 125 kHz key fob can be copied. |
| [Emulate a tag with a Chameleon](https://pinout.itgg.space/workbench.html?mission=chameleon-emulate) | Intermediate | 8&nbsp;min | Make a Chameleon Ultra pretend to be an NTAG215 tag and read it with an ACR122U on a computer. |
| [A reader meets an emulator](https://pinout.itgg.space/workbench.html?mission=pn532-chameleon) | Intermediate | 10&nbsp;min | Read a card with an Uno and a PN532 board over I²C, then show that a Chameleon Tiny emulating that card gives the same answer. |

</details>

<details>
<summary><b>CAN bus</b> &nbsp;·&nbsp; 5 missions &nbsp;—&nbsp; Build a bench bus, watch it, control it and log it.</summary>

| Mission | Level | Time | What you do |
|---|---|:-:|---|
| [Sniff a CAN bus](https://pinout.itgg.space/workbench.html?mission=can-sniff) | Intermediate | 12&nbsp;min | Build a two-node CAN bus on the bench: an Uno sends frames through an MCP2515 module, and a CANable shows them on the computer. |
| [Switch an LED over CAN](https://pinout.itgg.space/workbench.html?mission=can-control) | Intermediate | 12&nbsp;min | Send CAN frames from a computer through a CANtact, and have an Uno with an MCP2515 module switch an LED on and off. |
| [Bring a CAN bus into Linux](https://pinout.itgg.space/workbench.html?mission=usbtin-linux) | Intermediate | 10&nbsp;min | Connect a USBtin to the bench CAN bus and use Linux’s own CAN tools (SocketCAN) to watch the frames. |
| [Two adapters, one CAN bus](https://pinout.itgg.space/workbench.html?mission=can-two-adapters) | Intermediate | 10&nbsp;min | Connect a CANtact Pro and a ValueCAN 4-2 to each other and send frames from one to the other with python-can. |
| [Log a CAN bus to an SD card](https://pinout.itgg.space/workbench.html?mission=can-logger) | Intermediate | 12&nbsp;min | Record the frames of a bench CAN bus with a CANedge2 and read the log file on a computer. |

</details>

<details>
<summary><b>Side channels & faults</b> &nbsp;·&nbsp; 5 missions &nbsp;—&nbsp; How chips leak and fail, and how designers defend against it.</summary>

| Mission | Level | Time | What you do |
|---|---|:-:|---|
| [See AES in a power trace](https://pinout.itgg.space/workbench.html?mission=power-trace) | Advanced | 12&nbsp;min | Capture the power use of a small chip while it encrypts with AES, using the ChipWhisperer-Nano and its built-in target. |
| [Hear a password check in the power](https://pinout.itgg.space/workbench.html?mission=husky-password) | Advanced | 14&nbsp;min | Use a ChipWhisperer-Husky to record the power of a target checking a password, and find the password one character at a time. |
| [Glitch a loop with a ChipWhisperer](https://pinout.itgg.space/workbench.html?mission=cw-glitch) | Advanced | 14&nbsp;min | Use the ChipWhisperer-Lite to insert tiny clock glitches into its own XMEGA target and make a counting loop give the wrong answer. |
| [Fault injection with a PicoEMP, safely](https://pinout.itgg.space/workbench.html?mission=picoemp-safety) | Advanced | 12&nbsp;min | Learn to use a PicoEMP safely and see what an electromagnetic pulse does to the practice board’s chip. |
| [ChipSHOUTER, safety first](https://pinout.itgg.space/workbench.html?mission=chipshouter-scan) | Advanced | 14&nbsp;min | Learn to operate a ChipSHOUTER safely and script a small fault-injection scan of the practice board from Python. |

</details>

## How it’s built

| Area | How it works |
|---|---|
| **3D models** | Every device is built in the browser from part builders (chips, connectors, headers, crystals, antennas, screens, cases) at real dimensions, with pins where the datasheet puts them. Each part is tagged, so it can be labelled, explained and highlighted. |
| **Rendering** | three.js and WebGL with real-time lighting and soft shadows. Models are double-sided and bounded, so antennas and connectors stay whole from every angle. Device pages load a model only when it is needed. |
| **Pages** | Static pages, one per device, generated from the device data. No build step for visitors, nothing to install, no account. |
| **Workbench** | A small circuit simulator. It knows each pin’s name, job and logic level, checks every wire against the mission, warns about 5 V on 3.3 V pins, and runs the mission’s program so parts react and the serial monitor fills up. Wires plug into real header, socket and pad positions and drape onto the bench. |
| **Accuracy** | Pinouts, port positions and silkscreen labels are checked against the makers’ datasheets and documentation. Where a detail could not be confirmed (an inner layout, a board colour) the model is a close approximation. |

## Use responsibly

Some of these tools can capture radio, clone cards or glitch chips. Pinout teaches how they work so you can learn, defend and test your **own** equipment, or equipment you have written permission to test. Every security category on the site carries that note.

## Author

Made by **Geevarghese K Thomas**. Pinout sits alongside the [ESP32 Workshop](https://esp32.itgg.space), the [Flipper Zero Workshop](https://flipper.itgg.space) and the [Pi 5 Workshop](https://rpi5.itgg.space).

<p><a href="https://www.itgg.space/"><img src="images/buttons/portfolio.png" alt="Portfolio: itgg.space" height="44"></a>&nbsp;<a href="https://www.linkedin.com/in/geevarghese-k-thomas"><img src="images/buttons/linkedin.png" alt="LinkedIn" height="44"></a>&nbsp;<a href="https://github.com/geevarghesekthomas84-sys"><img src="images/buttons/github.png" alt="GitHub" height="44"></a>&nbsp;<a href="https://buymeacoffee.com/geevarghes2"><img src="images/buttons/coffee.png" alt="Buy me a coffee" height="44"></a></p>

If Pinout helped you learn something, a coffee keeps new devices and missions coming.

<sub>Screenshots and text in this repository © Geevarghese K Thomas, all rights reserved. All product names, logos and brands belong to their owners; Pinout is not affiliated with or endorsed by any of them.</sub>
