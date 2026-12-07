# AI-Powered PPE Safety Detection Robot

## Project Overview
An AI-powered robot designed to improve workplace safety through automated Personal Protective Equipment (PPE) detection. The system uses a YOLO26s model running on a Raspberry Pi with a Hailo AI HAT to identify PPE violations, provide audio safety warnings, and log noncompliance events.

## Repository Contents
- **Python Script:** Handles camera input, AI detection, audio notifications, and serial communication.
- **HEF Model:** Compiled PPE detection model for the Hailo AI HAT.
- **Arduino Code:** Controls robot movement and receives commands from the Raspberry Pi.


## Project Files & Downloads

Large project files are hosted on Google Drive due to GitHub file size limitations.

- [Download Complete Cad Model Assembly Files (ZIP)](https://drive.google.com/file/d/1nfZ6rbOHmmlxEG7-rDOdxLs1FW1I_lUs/view?usp=drive_link)

The archive includes the parts and Assembly model


## Hardware Requirements
Purchase all components listed in the project Bill of Materials (BOM).

## Setup Instructions

### 1. Assemble the Robot
- Assemble the robot using the provided BOM and CAD files.
- Connect the motors, motor driver, Arduino, Raspberry Pi, camera, and Hailo AI HAT.
- Verify all power and wiring connections.

### 2. Configure the Raspberry Pi
- Install Raspberry Pi OS.
- Install the required Hailo drivers and runtime.
- Connect and verify the camera and AI HAT.
- Clone this repository:

```bash
git clone https://github.com/Isaac-Cejas/PPE-Mobile-Detection-Robot.git
cd PPE-Safety-Robot
```

### 3. Upload Arduino Code
- Open the Arduino `.ino` file in Arduino IDE.
- Connect the Arduino to your computer.
- Select the correct board and port.
- Upload the code.

### 4. Connect the Raspberry Pi and Arduino
- Connect the Raspberry Pi to the Arduino using a USB serial connection.
- Verify that the serial port and baud rate match the Python script.
- Ensure both devices are communicating properly.

### 5. Install Python Dependencies
Install the required Python packages:

```bash
pip install -r requirements.txt
```

### 6. Run the Robot
- Confirm the camera and Hailo AI HAT are detected.
- Ensure the compiled `.hef` model is in the expected directory.
- Verify the Arduino serial connection.
- Start the Python program:

```bash
python3 main.py
```

The Raspberry Pi processes camera input using the Hailo AI accelerator and communicates with the Arduino through serial communication to control robot movement.

## Current Limitations
- Final prototype movement is limited to forward motion.
- Reported vision performance is approximately 85%.

## Technologies
Python, C++, Arduino, YOLO26s, Roboflow, Raspberry Pi, Hailo AI HAT, and ElevenLabs.
