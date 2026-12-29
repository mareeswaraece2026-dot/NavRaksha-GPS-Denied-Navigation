# NavRaksha – GPS Spoofing Detector

### Track: Defence | Deep Tech

## 1. Problem Statement
GPS spoofing is a threat in which false GPS signals can mislead a device about its actual location.

## 2. Proposed Solution
NavRaksha is a hardware-based GPS spoofing detection system that compares GPS-reported movement with actual physical movement measured by sensors.

## 3. Proposed Components
- ESP32 Microcontroller
- GPS Module
- IMU Sensor
- Magnetometer

## 4. Working Principle
1. GPS module provides location information.
2. IMU and magnetometer measure physical movement and orientation.
3. The system compares GPS data with sensor readings.
4. Suspicious inconsistencies trigger a GPS spoofing alert.

## 5. Expected Output
An alert displaying "GPS SPOOFED" when suspicious GPS movement is detected.

## 6. Project Status
Initial concept and proposed design.

## 7. Future Scope
Develop a working prototype and improve detection accuracy using AI.
