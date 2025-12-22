****High-Level System Architecture****

The proposed system architecture is designed as a layered and modular smart home control platform that enables hands-free interaction through eye tracking and gesture recognition. The system is centered around a Raspberry Pi 5, which acts as both the vision-processing unit and the local control hub, while providing a web-based interface for monitoring and interaction.

* **User Layer**

  The User Layer represents the interaction point between the human user and the system. The user interacts with the system in two ways:

  * Eye movements, which are captured by the camera module and interpreted as control commands.

  * Web access, through a standard web browser, which allows the user or caregiver to monitor system status and receive real-time feedback.

    This dual interaction model improves accessibility while maintaining flexibility for configuration and supervision.

* **Hardware Layer**

   The Hardware Layer consists of the Camera Module v3, used for real-time image acquisition, and the GPIO pins, which provide physical control signals to external devices. The camera communicates with the Raspberry Pi via the CSI-2 interface, ensuring low-latency and high-throughput video capture.

* ****Processing Layer****

  The Processing Layer is responsible for interpreting raw visual data and translating it into actionable commands. It includes:

  * Eye Tracking Engine, which extracts facial landmarks and eye position data from video frames.

  * Gesture Recognition Module, which analyzes eye movements and blinking patterns to detect intentional gestures.

  * Device Controller, which maps recognized gestures to device-specific control actions and manages device state.

* ****Service Layer****

  The Service Layer provides backend functionality and inter-process communication. It includes:

  * FastAPI Backend, which exposes RESTful APIs for system control, configuration, and data access.

  * WebSocket Server, which enables real-time, bidirectional communication with the web client for instant status updates.

  * Local Storage, used to store device states, configuration settings, and system logs locally to ensure privacy and offline operation.

* ****Interface Layer****

  The Interface Layer hosts the Web UI Server, which delivers a browser-based user interface. This interface allows real-time visualization of device states and system activity, and supports system supervision without requiring physical interaction.

* ****IoT Device Layer****

  The IoT Device Layer consists of household appliances controlled by the system. A relay module receives low-voltage digital control signals (5V) from the Raspberry Pi’s GPIO pins and safely switches high-voltage AC power (220V) to connected devices such as:

  * Lights

  * Fans

  * Television

  * Air Conditioner

<img width="900" height="850" alt="Eye Tracking IoT Control-2025-12-22-123432" src="https://github.com/user-attachments/assets/6a5b5f40-9350-495a-9e9c-7a60f77ba53c" />

****Sequence Diagram: Gaze-Based Device Control****

This sequence diagram describes the interaction flow of the gaze-based smart home control system, illustrating how user input is translated into physical device actions.

The interaction begins when the user performs an eye movement or a blink, which represents an intentional control command. This visual input is captured in real time by the camera module and transmitted as a video frame to the Raspberry Pi.

Upon receiving the video frame, the Raspberry Pi performs a series of internal processing steps. First, face and eye detection algorithms identify relevant facial landmarks and eye regions. Next, gaze analysis is conducted to determine the direction of the user’s gaze and to detect blinking patterns. Based on this analysis, the system maps the detected gesture to a corresponding high-level control command.

After command generation, the Raspberry Pi sends a JSON-formatted control message to the ESP32 microcontroller over a WiFi connection. The ESP32 parses the received command to identify the target device and the required action.

Finally, the physical response of the IoT device provides implicit feedback to the user, confirming that the requested action has been successfully executed.

<img width="800" height="600" alt="Eye Tracking IoT Control-2025-12-22-124758" src="https://github.com/user-attachments/assets/825cc5e8-dee8-4840-b298-78a98b3d8597" />
