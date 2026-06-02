# Wearable-Air-Quality-Pendant
Wearable Air Quality Pendant 🌬️  A compact, battery-powered air quality monitor built with the STM32U083 microcontroller and SGP40 TVOC sensor. The device continuously measures air quality and provides real-time feedback through RGB LEDs and audio alerts. Features custom PCB design, USB-C charging, and a wearable pendant form factor.

# 🌬️ Wearable Air Quality Pendant

A compact, battery-powered wearable device that continuously monitors indoor air quality using the SGP40 TVOC sensor and provides real-time visual and audio feedback to the user.

## 📖 Overview

Indoor air pollution can significantly affect human health, causing respiratory problems and reducing overall well-being. This project is a wearable air quality monitoring pendant designed to measure Total Volatile Organic Compounds (TVOC) in real time and alert users when air quality deteriorates.

The system is built around the STM32U083KCU6 ultra-low-power microcontroller and Sensirion SGP40 air quality sensor. The device provides intuitive status indication through RGB LEDs and buzzer alerts, allowing users to instantly understand air quality conditions without requiring a display.

---

## ✨ Features

* Real-time TVOC monitoring
* Compact wearable pendant design
* STM32 ultra-low-power architecture
* USB Type-C charging
* Li-Po battery powered
* RGB LED status indicators
* Audio alert notifications
* Custom PCB design
* Low power consumption for extended battery life

---

## 🔧 Hardware Specifications

### Main Components

| Component     | Description                                    |
| ------------- | ---------------------------------------------- |
| STM32U083KCU6 | Ultra-low-power ARM Cortex-M0+ Microcontroller |
| SGP40-D-R4    | Digital VOC Air Quality Sensor                 |
| MCP73832      | Single-cell Li-Po Battery Charger              |
| ADPL44002     | Low Dropout Voltage Regulator                  |
| RGB LEDs      | Visual Air Quality Indicators                  |
| Piezo Buzzer  | Audio Alert System                             |

---

## 📊 Air Quality Classification

| TVOC Index | Status         | LED Indication |
| ---------- | -------------- | -------------- |
| 0 - 200    | Good           | Green          |
| 201 - 300  | Warning        | Yellow         |
| 301 - 500  | Alarm          | Red            |
| > 500      | Critical/Error | Flashing Red   |

---

## 🔋 Power System

* USB Type-C Charging
* Single-cell Li-Po Battery
* MCP73832 Charge Management
* 2.5V Regulated Supply
* Low Power Embedded Design

---

## 🛠️ Software Features

* Non-blocking task scheduling
* Real-time sensor acquisition
* RGB LED animations
* Audio feedback using RTTTL melodies
* UART debugging support
* Error detection and handling

---

## 📚 Libraries Used

```cpp
#include <DFRobot_SGP40.h>
#include <PlayRtttl.hpp>
#include <ptScheduler.h>
```

---

## 🖥️ Development Tools

* EasyEDA
* STM32 Arduino Core
* Arduino IDE
* ST-Link Programmer
* 3D Printed Enclosure

---

## 📷 Project Images

### PCB Design

* Schematic Design
* PCB Layout
* 3D PCB Render

### Final Hardware

* Fully Assembled PCB
* Enclosure Assembly
* Wearable Pendant

---

## 🚀 Future Improvements

* Bluetooth Low Energy (BLE) Connectivity
* Mobile Application Integration
* Data Logging
* Cloud Dashboard
* Additional Environmental Sensors
* Rechargeable Battery Monitoring

---

## 📄 License

This project is released under the MIT License.

---

## 👨‍💻 Author

Designed and Developed by Sivadhas Ganamoorthy

Embedded Systems | IoT Development | PCB Design | Firmware Engineering
