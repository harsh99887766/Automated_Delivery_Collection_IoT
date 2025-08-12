# Automatic Delivery Collection Box

An IoT-enabled secure box designed to be placed outside your home for contactless delivery collection. When you're not at home and a delivery arrives, you can remotely open and close the box via a Flutter-based mobile app. The system provides real-time status updates and live video feed of the parcel being placed inside.

---

## Table of Contents
- [Project Overview](#project-overview)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [System Architecture](#system-architecture)
- [Setup & Installation](#setup--installation)
- [Usage](#usage)
- [MQTT Communication](#mqtt-communication)
- [Hardware Components](#hardware-components)
- [Contributing](#contributing)

---

## Project Overview

The Automatic Delivery Collection Box ensures secure, contactless delivery even when you are away. It combines IoT hardware, MQTT communication, and mobile app control to enable remote unlocking, status monitoring, and live video streaming, providing peace of mind during parcel delivery.

---

## Features

- Remote open/close control of the delivery box door via mobile app
- Real-time status updates on door position, lock status, and parcel presence
- Live video feed from an onboard camera showing the parcel being placed
- Secure MQTT communication over WiFi (IEEE 802.11) using HiveMQ broker
- Lightweight Flutter mobile app for intuitive control and monitoring

---

## Tech Stack

- **IoT Hardware:** ESP32 microcontroller, camera module, sensors, servo/motor for locking mechanism
- **Communication Protocol:** MQTT over WiFi (IEEE 802.11)
- **MQTT Broker:** HiveMQ
- **Mobile App:** Flutter (iOS and Android)

---

## System Architecture

1. **ESP32 Module:** Controls the physical locking mechanism and sensors (door open/close, lock status, object detection), streams live video, and communicates with the MQTT broker.
2. **MQTT Broker (HiveMQ):** Central message hub for device and app communication.
3. **Flutter Mobile App:** Subscribes to MQTT topics to receive real-time status updates and sends commands to the box.

---

## Setup & Installation

### Hardware Setup

- Assemble the delivery box with the ESP32, locking mechanism, sensors, and camera.
- Connect sensors to appropriate GPIO pins.
- Set up power supply for continuous operation.

### Software Setup

1. **ESP32 Firmware:**
   - Program the ESP32 with Arduino IDE or PlatformIO.
   - Configure WiFi credentials and HiveMQ broker details in the code.
   - Upload the firmware to the ESP32.

2. **MQTT Broker:**
   - Use the public HiveMQ broker or set up your own HiveMQ instance.
   - Ensure the broker is accessible over the internet.

3. **Flutter Mobile App:**
   - Clone the app repo (if separate).
   - Configure MQTT broker settings.
   - Build and install the app on your mobile device.

---

## Usage

- When a delivery arrives, receive notification via the app.
- Open the box remotely to allow the delivery person to place the parcel inside.
- Monitor the live video feed through the app to verify delivery.
- Close and lock the box remotely once the parcel is inside.
- Check real-time status of door, lock, and parcel presence.

---

## MQTT Communication

- **Topics used:**
  - `deliverybox/door/status` — reports door open/closed status
  - `deliverybox/lock/status` — lock/unlock status
  - `deliverybox/object/status` — parcel presence detection
  - `deliverybox/camera/stream` — video feed stream URL or data
  - `deliverybox/commands` — commands sent from app (open, close, lock, unlock)

- **Broker:** HiveMQ public broker or private HiveMQ instance
- **Protocol:** MQTT over WiFi (IEEE 802.11)

---

## Hardware Components

- ESP32 development board
- Servo motor and lock mechanism
- Door sensor (reed switch or magnetic sensor)
- Object presence sensor (Ultrasonic sensor)
- Camera module compatible with ESP32 (e.g., OV2640)
- Power supply (battery or mains adapter)
- Delivery box enclosure

---
## Project Presentation

You can view the project presentation slides here:  
[Automatic Delivery Collection Box - Presentation (PPT)](https://github.com/atharva-godbole/Automatic_Delivery_Collection_IoT/blob/main/Smart%20delivery%20collection%20box_final.pptx)
---
## Contributing

Contributions and suggestions are welcome! Feel free to open issues or submit pull requests to improve features or fix bugs.

---
