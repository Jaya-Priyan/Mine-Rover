# 🛠️ Mine Rover - Hazardous Gas Detection using Arduino

This project involves the development of a **Mine Rover** that can detect hazardous gases in underground or confined environments. The rover is controlled via Bluetooth and uses sensors to monitor air quality in real-time. It is equipped with four DC motors for enhanced mobility and powered by a 18650 lithium-ion battery.

## 🚀 Project Overview

The **Mine Rover** is a mobile robotic system designed to:

- Detect harmful gases (like LPG, smoke, methane) using the MQ-2 gas sensor.
- Send real-time data wirelessly using the HC-05 Bluetooth module.
- Move using four DC motors driven by an L293D motor driver.
- Be controlled through a mobile app via Bluetooth.
- Operate on a compact and rechargeable 18650 lithium-ion battery.

## 🧰 Components Used

| Component              | Quantity | Description                                       |
|-----------------------|----------|---------------------------------------------------|
| Arduino Uno           | 1        | Main microcontroller board                        |
| MQ-2 Gas Sensor       | 1        | Detects smoke, LPG, methane, etc.                 |
| HC-05 Bluetooth Module| 1        | Enables wireless communication                    |
| L293D Motor Driver    | 1        | Controls four DC motors (2 channels × 2 chips or 2 ICs) |
| DC Motors             | 4        | For 4-wheel movement                              |
| Robot Chassis         | 1        | Base frame for mounting components                |
| 18650 Li-ion Battery  | 1        | Rechargeable battery for power supply             |
| Battery Holder + Switch| 1       | To securely connect the battery                  |
| Jumper Wires          | -        | For connections                                   |
| Breadboard (Optional) | 1        | For prototyping                                   |

## ⚙️ Circuit Connections

| Module         | Arduino Pin     |
|----------------|------------------|
| MQ-2 A0        | A0               |
| HC-05 TX       | RX (Pin 0)       |
| HC-05 RX       | TX (Pin 1 via voltage divider) |
| L293D IN1/IN2  | D2 / D3          |
| L293D IN3/IN4  | D4 / D5          |
| L293D EN1/EN2  | D6 / D7 (with PWM optional) |

**Note:** For 4 motors, you can either use 2 L293D ICs or an L298N motor driver (which supports 2 motors per channel with enough current).

# APP LINK : https://bluetooth-rc-car.en.softonic.com/android