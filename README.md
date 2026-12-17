<p><img src="assets/banner.svg" width="100%" alt="Samuli Pylkkönen, RF and embedded systems engineer. Software-defined radio, firmware and PCB design. Finland, open to relocation."></p>

I'm an electronics and radio engineer (B.Eng., Oulu University of Applied Sciences, 2026) working where radio, firmware and hardware meet. I have worked professionally with software-defined radios, RF measurements and test automation in a defence-sector environment. In my own time I design a sports watch from the component level up.

**I'm looking for a role in RF engineering, signal processing or embedded systems,** in Finland or abroad.

[![LinkedIn](https://img.shields.io/badge/Contact_me_on_LinkedIn-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/samuli-p-797386b4/)
[![Thesis](https://img.shields.io/badge/Read_my_thesis-0f1c2b?style=for-the-badge)](https://urn.fi/URN:NBN:fi:amk-202602213242)

## Featured projects

### [Passive RF detection and direction finding](https://github.com/slimmpylk/Passive-RF-Signal-Detection-and-Localization-Using-Unmanned-Platforms)

<a href="https://github.com/slimmpylk/Passive-RF-Signal-Detection-and-Localization-Using-Unmanned-Platforms"><img src="assets/thesis.webp" width="100%" alt="Left: the prototype hardware, with a bladeRF, Raspberry Pi 5, two antennas, GNSS antenna and power bank. Right: a field-test map with the driven route, signal-strength heatmap and bearing lines towards the transmitter."></a>

A battery-powered receiver that finds where a radio signal comes from without transmitting anything itself. It reads two antennas coherently, turns the phase difference into an angle of arrival, and combines that with signal strength and GNSS position to draw bearings and a heatmap on a map. I put the hardware together, wrote the capture and mapping software, added phase calibration, and tested it outdoors against a fixed transmitter (the red mark above).

`Python` `bladeRF 2.0 micro xA9` `Raspberry Pi 5` `GNSS` `Phase interferometry` · Bachelor's thesis, 2026

### [Sköll Ultra, a sports watch from scratch](https://github.com/slimmpylk/Skoll_Ultra)

<a href="https://github.com/slimmpylk/Skoll_Ultra"><img src="assets/skoll-ultra.svg" width="100%" alt="Left: component placement on the 46 mm main board, drawn from the KiCad file. Right: the case stack from cover glass to rear window, 16.75 mm in this revision."></a>

An outdoor watch with a target of 30 hours of GNSS tracking with heart rate. Two custom boards carry the processor, dual-band GNSS, Wi-Fi 6, AMOLED display, motion sensors and optical heart rate. Before layout I modelled the whole case to see whether the battery, boards and buttons fit in 51 mm. So far they do, on paper.

**Status:** schematics drafted for both boards, now being verified against datasheets. Placement has started. Routing comes next, then the first prototype and firmware.

`KiCad` `Ambiq Apollo510B` `nPM1300` `nRF7002` `u-blox MAX-F10S` · Personal project, in progress

### More hardware and firmware

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/slimmpylk/qt-puppycam"><img src="assets/qt-puppycam.svg" width="100%" alt="Diagram of qt-puppycam: camera and microphone feed motion and sound triggers, a clip recorder, Telegram alerts and an HTTP stream."></a>
<h4><a href="https://github.com/slimmpylk/qt-puppycam">qt-puppycam</a></h4>
Security camera software for Raspberry Pi 5. Streams live video, detects motion and sound, and sends a clip that starts before the event. Runs as a systemd service and recovers when the camera is unplugged.
<br><br>
<code>C++20</code> <code>Qt 6</code> <code>V4L2</code> <code>ALSA</code> <code>systemd</code>
</td>
<td width="50%" valign="top">
<a href="https://github.com/slimmpylk/PCB-project-stm32.02"><img src="assets/weather-station.webp" width="100%" alt="The finished weather station circuit board with STM32WB microcontroller and LCD."></a>
<h4><a href="https://github.com/slimmpylk/PCB-project-stm32.02">STM32WB weather station</a></h4>
Temperature and humidity station with a Bluetooth-capable microcontroller, taken from schematic to a soldered board in a team of three.
<br><br>
<code>KiCad</code> <code>STM32WB</code> <code>PCB design</code> <code>SMD soldering</code>
</td>
</tr>
</table>

- **[RobotFramework-Nrf5340](https://github.com/slimmpylk/RobotFramework-Nrf5340)**: Zephyr firmware for the nRF5340, tested on the real board over UART with Robot Framework, plus GoogleTest unit tests for the parsers.
- **[ugreen-mouse-fix](https://github.com/slimmpylk/ugreen-mouse-fix)**: a Linux daemon that makes a wireless mouse's broken side buttons work, written after decoding its raw HID data.
- **GPS tracker for my dog**: LilyGO T-A7670E firmware, designed to report to a Traccar server. The repository is private, but I'm happy to walk you through it.

## Tools I use

| Area | What I use |
|---|---|
| **Radio** | Software-defined radio (bladeRF, USRP), GNU Radio, RF measurements, angle-of-arrival estimation |
| **Embedded** | C, C++, Zephyr RTOS, nRF5340, STM32, ESP32, embedded Linux on Raspberry Pi |
| **Hardware** | KiCad, schematic and PCB design, SMD soldering |
| **Software and test** | Python, Qt 6, Robot Framework, GoogleTest, CMake, Git, Linux |
| **Learning now** | FPGA design in VHDL with Intel Quartus and cocotb |

## Working on now

- **Sköll Ultra:** checking every schematic against the datasheets before layout.
- **FPGA signal detector for the bladeRF:** mixer, decimating FIR filter and power detector in VHDL. I'll publish the repository when the first version works.

<br>

<img src="assets/hati.webp" width="110" align="left" alt="Hati, a Blue Heeler">

**This is Hati.** We run canicross together, and he is the reason for the dog camera, the GPS tracker and half of my other side projects. In Norse myth the wolf Hati chases the moon and Sköll chases the sun, which is how the watch got its name.

<br clear="left">
