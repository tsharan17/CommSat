<div align="center">

<img src="docs/images/banner.svg" alt="CommSat" width="100%">

# CommSat

## ***"A tiny satellite that phones home"***

**A solar-powered model satellite that measures its surroundings and radios them to a ground receiver.**<br>
Temperature, pressure, humidity and acceleration, sent between two ESP32 boards over ESP-NOW.

[![license: MIT](https://img.shields.io/badge/license-MIT-blue)](LICENSE)
![platform: ESP32](https://img.shields.io/badge/platform-ESP32-e7352c?logo=espressif&logoColor=white)
![language: Arduino C++](https://img.shields.io/badge/language-Arduino%20C%2B%2B-00979d?logo=arduino&logoColor=white)
![radio: ESP-NOW](https://img.shields.io/badge/radio-ESP--NOW-6f42c1)

**[How it works](#how-it-works)** · **[Wiring](#wiring)** · **[Run it yourself](#run-it-yourself)**

<table>
  <tr>
    <td align="center" width="25%"><h3>🌡️ Sense</h3><sub>Temperature, humidity, pressure and 3-axis acceleration</sub></td>
    <td align="center" width="25%"><h3>📡 Transmit</h3><sub>One packet every <b>2 seconds</b>, no router needed</sub></td>
    <td align="center" width="25%"><h3>🛰️ Receive</h3><sub>A second ESP32 checks each packet and prints it</sub></td>
    <td align="center" width="25%"><h3>🔋 Self-powered</h3><sub>Solar panel, Li-ion cell and a 5 V boost converter</sub></td>
  </tr>
</table>

> **The idea:** the core loop of a real communication satellite (collect, power itself, transmit, receive on the ground)
> built from hobby parts you can hold in one hand.

</div>

---

## Contents

[The problem](#the-problem) · [What it measures](#what-it-measures) · [How it works](#how-it-works) · [Wiring](#wiring) · [Run it yourself](#run-it-yourself) · [Repository map](#repository-map) · [What is and is not covered](#what-is-and-is-not-covered) · [Tech stack](#tech-stack) · [Licence](#licence)

## The problem

> [!NOTE]
> Satellite communication is usually taught with diagrams. CommSat makes it something you can wire up,
> switch on and watch: a sender that plays the satellite and a receiver that plays the ground station.

## What it measures

| Reading | Sensor | Interface | Unit |
|---|---|---|---|
| Temperature | DHT11 | Digital, GPIO 4 | °C |
| Humidity | DHT11 | Digital, GPIO 4 | % |
| Pressure | BMP280 (address `0x76`) | I2C | hPa |
| Acceleration X, Y, Z | MPU6050 | I2C | m/s² |

> [!IMPORTANT]
> Earlier notes in this repository listed an **ADXL345** accelerometer. The sender code uses the
> **MPU6050** (`Adafruit_MPU6050`). Both sit on the same I2C pins, but the ADXL345 will not work
> with this firmware without a code change.

## How it works

```mermaid
flowchart LR
    SUN([Solar panel]) --> CH[TP4056<br/>charger] --> BAT[(Li-ion cell)]
    CH --> BST[MT3608<br/>boost to 5 V] --> TX
    DHT[DHT11] --> TX[Sender ESP32]
    BMP[BMP280] --> TX
    MPU[MPU6050] --> TX
    TX -->|ESP-NOW packet<br/>every 2 s| RX[Receiver ESP32]
    RX --> SER([Serial Monitor<br/>115200 baud])
```

Both boards share the same packet layout: six `float` values (temperature, pressure, humidity, accelX,
accelY, accelZ). The receiver accepts a packet only when its length matches, and prints an error
otherwise. The sender prints `Success` or `Fail` for every transmission.

## Wiring

<details open>
<summary><b>Sensors to the sender ESP32</b></summary>

| Module | Module pin | ESP32 |
|---|---|---|
| BMP280 | SDA / SCL | GPIO 21 / GPIO 22 |
| MPU6050 | SDA / SCL | GPIO 21 / GPIO 22 |
| DHT11 | Data | GPIO 4 |
| ESP-NOW | none | Built-in radio, no pins |

</details>

<details open>
<summary><b>Power system</b></summary>

| From | To |
|---|---|
| Solar panel + / − | TP4056 IN+ / IN− |
| TP4056 BAT+ / BAT− | Li-ion battery + / − |
| TP4056 OUT+ / OUT− | MT3608 VIN+ / VIN− |
| MT3608 VOUT+ | ESP32 VIN (5 V input) |
| MT3608 VOUT− | ESP32 GND |

Set the MT3608 to 5 V with a multimeter **before** connecting the ESP32.

</details>

## Run it yourself

You need two ESP32 boards and the Arduino IDE with the `esp32` board package.

1. Install the libraries: **DHT sensor library**, **Adafruit BMP280**, **Adafruit MPU6050** and **Adafruit Unified Sensor**.
2. Flash `CommSat-ReceiverCode/CommSat-ReceiverCode.ino` to the ground board, open the Serial Monitor at **115200** and copy the `Receiver MAC` it prints.
3. In `CommSat-SenderCode/CommSat-SenderCode.ino`, replace `receiverAddress[]` with that MAC address.
4. Wire the sensors, then flash the sender.
5. Watch the readings arrive on the receiver.

> [!TIP]
> The callbacks use the newer ESP-NOW signatures (`esp_now_recv_info`, `wifi_tx_info_t`). If they fail to
> compile, update the ESP32 board package.

## Repository map

| Path | What is in it |
|---|---|
| `CommSat-SenderCode/` | Satellite side: reads the sensors and transmits |
| `CommSat-ReceiverCode/` | Ground side: receives, checks and prints |
| `docs/images/` | README banner |

## What is and is not covered

| Piece | Status |
|---|---|
| Sensor reading, ESP-NOW link, length check | In the code |
| Missing sensor at start-up | Reported on Serial and skipped; its readings are then not valid |
| Encryption | Off (`peerInfo.encrypt = false`) |
| Range, battery life, solar charging time | Not measured in this repository |

## Tech stack

ESP32 · Arduino C++ · ESP-NOW · DHT11 · BMP280 · MPU6050 · TP4056 · MT3608

## Licence

[MIT](LICENSE).
