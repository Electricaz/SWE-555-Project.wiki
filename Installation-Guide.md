The installation guide provides step-by-step instructions to help you set up and install the fire detection system. Before proceeding with the installation, make sure you have the necessary hardware components and software dependencies ready.

## Hardware Requirements:
1. ESP32 microcontroller board
2.Temperature sensor
3. Gas detector sensor
4. Power supply
5. Connecting wires

## Software Dependencies:
1. Arduino IDE (Integrated Development Environment)
2. ESP32 board package for Arduino IDE
3. Required libraries for the temperature and gas detector sensors

Follow these steps to install the fire detection system:
## Setting up the Hardware:
* Connect the temperature sensor to the ESP32 microcontroller using the appropriate pins. Ensure a secure and reliable connection.
* Connect the gas detector sensor to the ESP32 microcontroller using the designated pins. Double-check the connections to avoid any loose or incorrect wiring.
* Connect the power supply to the ESP32 microcontroller to provide the necessary power.

## Installing the Software:
* Download and install the Arduino IDE from the official Arduino website (https://www.arduino.cc/en/software).
* Open the Arduino IDE and navigate to "File" > "Preferences."
In the "Preferences" window, locate the "Additional Boards Manager URLs" field and add the ESP32 board package URL: [Insert ESP32 board package URL]
* Click "OK" to save the preferences.
* Navigate to "Tools" > "Board" > "Boards Manager."
* In the "Boards Manager" window, search for "ESP32" and install the ESP32 board package.
* Once the installation is complete, select the appropriate ESP32 board from the "Tools" > "Board" menu.

## Installing Required Libraries:
* Open the Arduino Library Manager by navigating to "Sketch" > "Include Library" > "Manage Libraries."
* Search for the required libraries for the temperature and gas detector sensors.
* Install the libraries by clicking the "Install" button next to each library.

## Downloading the Fire Detection System Code:
* Visit the GitHub repository for the fire detection system ([https://github.com/Electricaz/SWE-555-Project](https://github.com/Electricaz/SWE-555-Project))
/
[SWE-555-Project](https://github.com/Electricaz/SWE-555-Project)).
* Click on the "Code" button and select "Download ZIP" to download the project code as a ZIP file.
* Extract the downloaded ZIP file to a convenient location on your computer.

## Uploading the Code to the ESP32 Microcontroller:
* Open the extracted project folder and locate the main Arduino sketch file (typically with the .ino extension).
* Connect the ESP32 microcontroller to your computer using a USB cable.
* Open the Arduino IDE and navigate to "File" > "Open."
* Browse to the location of the main Arduino sketch file and open it.
* Review the code and make any necessary configurations or customizations based on your setup.
* Click the "Upload" button in the Arduino IDE to compile and upload the code to the ESP32 microcontroller.

## Verifying the Installation:
* After successful code upload, open the serial monitor in the Arduino IDE to monitor the system output.
* Ensure that the temperature and gas readings are displayed correctly in the serial monitor.
* Test the fire detection mechanism by exposing the sensors to appropriate stimuli (e.g., high temperature or gas concentration) and verify that the system triggers the alarm notification.