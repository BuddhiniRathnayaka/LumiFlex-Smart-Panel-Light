# Lumi-Flex: Customizable Smart Panel Light

**Embedded Systems | IoT | Electronic Product Design**

## Project Overview
Lumi-Flex is a WiFi-enabled smart panel lighting system that provides adjustable brightness and tunable color temperature for improved user comfort in work and relaxation environments. The system integrates an ESP32-based embedded controller with a mobile application for real-time wireless control.

This project demonstrates skills in embedded firmware development, IoT communication, PWM-based LED control, PCB design, and hardware–software integration.

---

## System Features
- Adjustable brightness using PWM dimming
- Tunable color temperature with warm and cool LED channels
- Wireless control via mobile application
- Real-time communication using WebSockets
- Persistent storage of user settings

---

## Technical Description
The ESP32 microcontroller controls warm and cool LED channels using hardware PWM. Brightness and color temperature inputs received wirelessly from a Flutter-based mobile app are processed in real time and mapped to PWM duty cycles. WiFi connectivity is managed using AP and STA modes, enabling easy configuration and reliable operation.

---

## Technologies Used
- **Hardware:** ESP32, LED driver circuitry
- **Firmware:** Arduino (ESP32), Embedded C/C++, PWM control
- **Networking:** WiFi, WebSockets, mDNS, JSON
- **Software:** Flutter (Dart)
- **Design Tools:** KiCad, Proteus, Arduino IDE / Arduino Cloud

---

## Applications
- Smart home and workspace lighting
- Human-centric lighting systems
- Energy-efficient lighting solutions
- Educational and research demonstrations

---

## Repository Structure
