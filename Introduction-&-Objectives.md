## 1. Project Overview

This project aims to design and implement an innovative home automation control system that leverages Internet of Things (IoT) technologies and computer vision for hands-free and accessible smart home interaction. This system is designed to provide independence and improved quality of life for individuals with motor disabilities, while also offering an innovative human-computer interaction paradigm for general users.
The system enables users to control smart home devices through eye-tracking and gaze-based commands, eliminating the need for traditional physical interfaces such as switches or voice assistants.

## 2. Objectives

The main objectives of this project are:

* Develop a vision-based user interface capable of detecting and interpreting users’ eye movements, gaze direction, and blinking patterns in real time.
* Integrate this interface with an IoT control hub that manages smart home devices via wireless communication.
* Create WiFi-enabled prototype devices (e.g., lights, fans, temperature controllers) that respond to gaze-based commands.
* Design an accessible, low-cost, and reliable smart home control solution suitable for individuals with limited mobility and elderly users.

## 3. Scope

The scope of this project includes:

* Implementation of a vision processing module on a Raspberry Pi 4 equipped with a camera module for eye-tracking using MediaPipe or similar Python libraries.
* Development of an IoT control hub using an ESP32 microcontroller that communicates with the Raspberry Pi over WiFi.
* Integration of prototype smart devices that can be wirelessly controlled through the ESP32.
* Evaluation of system performance in terms of response time, accuracy, and user accessibility.

## 4. Target Hardware

* Raspberry Pi 5 (with ip camera for image capture and processing)
* ESP32 microcontroller (for IoT control and communication)
* WiFi-enabled prototype devices (e.g., smart light, fan, temperature controller)
* Power supply units and safety enclosures for all modules

## 5. Constraints

The system design must consider the following constraints:

* Power: Each module should operate efficiently under limited power conditions, suitable for continuous home use.
* Cost: Components should be cost-effective to allow for affordable scalability and real-world deployment.
* Safety: Electrical connections and enclosures must comply with basic electrical safety standards to prevent hazards.
* Camera Privacy: Indicator when camera is active; no data recording or transmission
* Testing Protocol: Comprehensive safety testing before live demonstrations
