# System Architecture

## 1. Architectural Overview

The IoT Integrated Accessible Smart Home System is designed as a layered and modular architecture that enables hands-free interaction with smart home devices using eye-gaze and blink-based gestures. The system integrates real-time computer vision, local decision-making, and network-based IoT control within a single coherent architecture.

At the center of the system is a Raspberry Pi 5, which functions as an edge computing and control hub. It continuously processes a video stream obtained from a camera source, detects gaze and blink gestures, converts these gestures into high-level control intents, and distributes these intents over the local network to device controllers or smart devices. A control interface (UI) is included in the architecture to allow visual feedback, configuration, and gesture-based navigation.

The architecture explicitly separates visual perception, intent generation, user interface logic, and device actuation, which improves scalability, maintainability, and system clarity.

---

## 2. Hardware Block Architecture

The following block diagram illustrates the main hardware components of the system and the high-level data and control flow between them.

![Hardware Block Diagram](https://github.com/user-attachments/assets/81edc842-5cde-4924-a497-1e0d891b0fe2)



**Key architectural notes:**
- The camera is treated as a generic video source, not tied to a specific hardware interface.
- The Raspberry Pi focuses on perception and decision-making.
- Physical device control is delegated to dedicated controllers (e.g., ESP32), ensuring electrical safety and modularity.
- The UI communicates with the same intent pipeline used by gaze-based control.

---

## 3. Layered System Architecture

![Layered System Architecture](https://github.com/user-attachments/assets/590738b4-ef26-42f0-a5e0-3048e8c8d984)



*Figure 2. Layered system architecture showing how user input is captured, processed on the Raspberry Pi, translated into gesture events and high-level intents, and delivered to IoT device controllers.*

### 3.1 User Layer

The User Layer represents the interaction point between the human user and the system.

Users interact primarily through eye-gaze direction and blink gestures, which serve as non-verbal control inputs. This interaction model is especially suitable for users with limited hand mobility or those who require alternative interaction methods.

The system also provides visual feedback to the user through the control interface and the physical response of the controlled devices.

---

### 3.2 Video Input Layer

The Video Input Layer is responsible for acquiring real-time visual data.

- Video frames are obtained from a configurable IP camera or smartphone camera stream over the local network.
- Frames are captured on the Raspberry Pi using OpenCV-based video capture and resized to a fixed resolution for stable processing.
- The architecture abstracts the camera as a video source, allowing different camera types to be used without changing the rest of the system.

If the video stream becomes unavailable, the system detects the failure and handles it according to predefined error-handling policies.

---

### 3.3 Processing Layer (Raspberry Pi 5)

The Processing Layer performs all computationally intensive tasks required for gesture recognition and control.

Key responsibilities include:
- Preprocessing of incoming frames (resizing, color space conversion),
- Extraction of face, eye, and iris landmarks using MediaPipe Face Mesh,
- Runtime performance monitoring (e.g., FPS measurements and logs).

All processing is executed locally on the Raspberry Pi to minimize latency, preserve user privacy, and avoid dependency on external services.

---

### 3.4 Gesture Detection and Event Generation Layer

This layer converts raw visual landmarks into meaningful interaction events.

**Eye-Gaze Detection**
- The relative position of the iris within the eye region is used to classify gaze direction as LEFT, RIGHT, CENTER, UP, or DOWN.
- A center tolerance region is applied to suppress minor, unintentional eye movements.

**Blink Detection**
- Eye Aspect Ratio (EAR) is used to determine eye-open and eye-closed states.
- Blink duration is analyzed to distinguish between short blinks and long blinks.

**Stability Mechanisms**
- Gaze-based events are emitted only if the detected gaze direction remains stable for a predefined duration.
- These mechanisms significantly reduce false positives and unintended commands.

The output of this layer consists of discrete events such as LOOK_LEFT, LOOK_RIGHT, SHORT_BLINK, and LONG_BLINK.

---

### 3.5 Intent Mapping Layer

The Intent Mapping Layer translates detected events into device-agnostic control intents.

Rather than binding gestures directly to specific devices, the system generates abstract intents such as:
- NAV_LEFT, NAV_RIGHT
- SELECT
- CONFIRM or TOGGLE

This abstraction allows the same gesture set to be reused across different devices and user interfaces and enables flexible system expansion.

---

### 3.6 User Interface Layer

The User Interface Layer provides visual feedback and interaction management.

The interface is designed to:
- Display system status, detected gestures, and active intents,
- Present navigable UI elements controlled using gaze and blinks,
- Allow configuration and calibration of system parameters,
- Support manual command input as a fallback interaction method.

The UI consumes the same intents generated by the system, ensuring consistency between gesture-based control and manual interaction.

---

### 3.7 Communication Layer

The Communication Layer handles the transfer of intents and status information over the local network.

- Control messages are encoded as JSON.
- Communication occurs over Wi-Fi or Ethernet (LAN).
- The architecture is transport-agnostic.

---

### 3.8 IoT Device Control Layer

The IoT Device Control Layer executes control intents on physical devices.

- ESP32-based controllers or LAN-enabled smart devices receive intents from the Raspberry Pi.
- Controllers translate intents into device-specific actions using GPIO, PWM, relay switching, or infrared transmission.
- This design avoids direct high-voltage switching from the Raspberry Pi.

Supported device categories include lighting systems, smart plugs, televisions, and other household appliances.

---

## 4. End-to-End Control Flow

![End-to-End Control Flow](https://github.com/user-attachments/assets/d95facec-e06d-4944-9d2e-8fe1a3bbd174)

**Figure 3:** System Sequence Diagram.

This diagram illustrates that the process starts with the user gazing or blinking at the video source (camera); the captured image data is then transmitted to the Raspberry Pi 5 for processing. The Raspberry Pi analyzes this data ('Gaze & blink analysis') and identifies the user's interaction intent (navigation or selection) via the Event Engine and Intent Mapper modules. Once validated by the Control Interface, this intent is converted into a final control command and sent via the Raspberry Pi to the Controller unit in JSON format. In the final stage, the Controller processes this command to execute the physical action on the target IoT Device, completing the loop by providing physical feedback (such as a light turning on or a sound) to the user indicating that the operation is complete.

---

## 5. Architectural Rationale

This architecture:
- Clearly separates perception, decision-making, interface logic, and actuation,
- Supports both gesture-based and interface-based control paths,
- Is scalable to multiple devices and controllers,
- Aligns with real-time constraints and privacy considerations,
- Is suitable for incremental implementation across project phases.
