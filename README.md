
# 🚗 Smart Parking Sensor System

## 📌 Project Overview
The Smart Parking Sensor System is an Arduino-based project designed to help drivers park safely by detecting the distance between a vehicle and nearby obstacles.

The system uses an ultrasonic sensor to measure distance and provides visual and audio warnings. As the obstacle gets closer, the buzzer beeps faster and the LED color changes.

## 🎯 Project Objectives
- Measure the distance between a vehicle and an obstacle.
- Provide visual warnings using LEDs.
- Provide audio warnings using a buzzer.
- Help drivers avoid collisions while parking.

## 🛠️ Components Used
- Arduino Uno
- HC-SR04 Ultrasonic Sensor
- Green LED
- Yellow LED
- Red LED
- Piezo Buzzer
- 3 × 220Ω Resistors
- Jumper Wires

## ⚙️ How It Works

| Distance | LED | Buzzer |
|---|---|---|
| Above 50 cm | Green | OFF |
| 20–50 cm | Yellow | Slow Beeping |
| 20 cm or less | Red | Fast Beeping |

## 🔌 Pin Connections

| Component | Arduino Pin |
|---|---|
| Ultrasonic TRIG | D9 |
| Ultrasonic ECHO | D10 |
| Green LED | D2 |
| Yellow LED | D3 |
| Red LED | D4 |
| Buzzer | D5 |
| Ultrasonic VCC | 5V |
| Ultrasonic GND | GND |

Each LED is connected through its own 220Ω resistor.

## 💻 Software and Simulation
- Arduino C++
- Wokwi Online Simulator

## 📁 Project Files
- `diagram.json` – Circuit design and wiring.
- `sketch.ino` – Arduino source code.
- `README.md` – Project documentation.

## ▶️ Simulation
The project is simulated using Wokwi. The ultrasonic sensor detects obstacle distance and controls the LEDs and buzzer accordingly.

## 🏁 Conclusion
This project demonstrates how an ultrasonic sensor, LEDs, and a buzzer can work together to create a simple parking assistance system.

It provides an interactive way to understand embedded systems and sensor-based applications.
