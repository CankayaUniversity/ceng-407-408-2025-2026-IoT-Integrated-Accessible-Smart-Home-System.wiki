**1. Overview**

The IoT Integrated Accessible Smart Home System enables users to control smart home devices through eye-tracking gestures such as looking left/right and short/long blinks.
Manual command execution is also supported as an alternative control method.

**2. Scope**

The system includes:

* Video input via an IP camera

* Eye-tracking and gesture recognition

* Smart home integrations (e.g., smart bulbs, smart plugs, Smart TVs)

**3. Target Users**

* Users with limited hand mobility

* Users unable to use voice assistants

* Anyone needing an alternative human–computer interaction method

**4. System Architecture**
**4.1 Image Capture Layer**

* Reads video stream from an IP camera.

* Processes frames on Raspberry Pi using OpenCV.

**4.2 Eye-Tracking & Gesture Layer**

* Detects face, eyes, and iris using MediaPipe Face Mesh.

* Recognizes gaze direction and blink gestures.

* Produces high-level events such as LOOK_LEFT, LOOK_RIGHT, SHORT_BLINK, LONG_BLINK.

**4.3 Smart Home Control Layer**

* Maps gesture events to navigation or device-control actions.

* Communicates with smart devices over LAN.

* Supports manual commands as a fallback control method.

**5. Hardware Requirements**

* Raspberry Pi 5 with network connectivity

* IP camera or smartphone streaming over LAN

* Smart devices such as:

  * Smart bulbs

  *  Smart plugs

   * Smart TV 

**6. Software Requirements**

* Raspberry Pi OS

* Python 3 environment

* Core libraries:

  * OpenCV

  * MediaPipe

  * NumPy

* Optional IoT libraries (MQTT, REST/SDK depending on device brand)

**7. Functional Requirements**

**7.1 Camera Input**

* Reads video from a configurable IP camera stream.

* Displays an error message if the connection fails.

**7.2 Face & Eye Detection**

* Detects a single user's face and extracts eye/iris landmarks.

**7.3 Gaze Direction**

* Classifies gaze into LEFT, RIGHT, CENTER, UP, or DOWN.

* Generates events when a gaze direction remains stable.

**7.4 Blink Detection**

* Recognizes short blinks as quick-action gestures.

* Recognizes long blinks as confirmation gestures.

**7.5 Debug Logging**

* Periodically logs FPS, gaze state, and gesture events.

**7.6 Optional GUI**

* Displays the camera feed with overlay information.

* Supports exit via keyboard.

**7.7 Smart Home Interaction**

* Converts gestures into actions such as navigation or toggling devices.

* Sends device commands via LAN protocols (MQTT or HTTP).

* Smart TV control may include channel switching, volume adjustment, or power toggling.

**7.8 Manual Command Mode**

* Allows users to issue commands manually through text input.

* Useful for configuration or accessibility alternatives.

**8. Non-Functional Requirements**

* Provides real-time processing on Raspberry Pi.

* Recovers gracefully from camera disconnections.

* Allows calibration of gesture sensitivity.

* Processes video locally for privacy.

* Minimizes false gesture triggers.

**9. Assumptions**

* Adequate lighting is present for stable eye tracking.

* Only one user appears on camera.

* The user can perform basic gaze and blink gestures.

**10. Constraints**

* Optimized for Raspberry Pi 5 hardware.

* Accuracy may degrade under extreme lighting.

* Tested primarily with mobile IP camera applications.