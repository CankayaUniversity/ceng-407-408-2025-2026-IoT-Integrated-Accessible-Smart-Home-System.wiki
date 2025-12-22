**1. Overview**

The IoT Integrated Accessible Smart Home System enables users to control smart home devices through eye-tracking gestures such as looking left/right and short/long blinks.
Manual command execution is also supported as an alternative control method.

**2. Scope**

The system includes:

* Video input via an IP camera
  * The system receives a real-time video stream from an IP camera or a smartphone connected over the local network.

* Eye-tracking and gesture recognition
  * The system analyzes eye movements and blink patterns from the video stream to detect user gestures.

* Smart home integrations (e.g., smart bulbs, smart plugs, Smart TVs)
  * Detected gestures are translated into commands that control supported smart home devices.

**3. Target Users**

* Users with limited hand mobility
  * Provides hands-free interaction for users who have difficulty using traditional input devices.

* Users unable to use voice assistants
  * Offers a non-verbal control method for users who cannot or prefer not to use voice commands.

* Anyone needing an alternative human–computer interaction method
  * Can be used by anyone seeking a different or more accessible interaction approach.

**4. System Architecture**
**4.1 Image Capture Layer**

* Reads video stream from an IP camera.
  * Continuously captures video data from a configurable IP camera source.

* Processes frames on Raspberry Pi using OpenCV.
  * Each video frame is processed locally on the Raspberry Pi using OpenCV for efficiency.

**4.2 Eye-Tracking & Gesture Layer**

* Detects face, eyes, and iris using MediaPipe Face Mesh.
  * Uses MediaPipe Face Mesh to accurately locate facial features and eye landmarks.

* Recognizes gaze direction and blink gestures.
  * Analyzes eye position and blink duration to identify user intentions.

* Produces high-level events such as LOOK_LEFT, LOOK_RIGHT, SHORT_BLINK, LONG_BLINK.
  * Converts low-level detections into meaningful system events.

**4.3 Smart Home Control Layer**

* Maps gesture events to navigation or device-control actions.
  * Associates detected gestures with specific user interface or device commands.

* Communicates with smart devices over LAN.
  * Sends control messages to smart devices using local network communication.

* Supports manual commands as a fallback control method.
  * Allows manual input when gesture-based control is unavailable or unsuitable.

**5. Hardware Requirements**

* Raspberry Pi 5 with network connectivity
  * Acts as the main processing unit for video analysis and device control.

* IP camera or smartphone streaming over LAN
  * Serves as the video input source for eye-tracking.

* Smart devices such as:

  * Smart bulbs

  *  Smart plugs

   * Smart TV 

**6. Software Requirements**

* Raspberry Pi OS
  * Provides a stable and optimized operating system for the Raspberry Pi.

* Python 3 environment
  * Used for implementing all core system components.

* Core libraries:
  * Essential libraries required for system functionality.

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