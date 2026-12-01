# ESP32 Gas Sensor Interface

## Project Overview
This project explains how to interface a
0–5V analog gas sensor with an ESP32
microcontroller safely.

## Objective
To measure analog sensor output using
the ESP32 ADC while protecting it from
excessive input voltage.

## Components Required
- ESP32 Development Board
- Analog Gas Sensor
- 12kΩ Resistor
- 20kΩ Resistor
- Capacitor
- Connecting Wires

## Voltage Divider
A voltage divider reduces the sensor's
0–5V output to approximately 3.125V
before connecting it to the ESP32 ADC.

## Noise Reduction
- Moving average filter
- Capacitor-based low-pass filter
- Proper grounding
- Stable power supply

## Applications
- Indoor air quality monitoring
- Gas leakage monitoring
- IoT-based sensor systems

## Author
Electrical Engineering Student# ESP32-Gas-Sensor-Interface
A project on interfacing a gas sensor with ESP32 for safe analog voltage measurement and noise reduction.
