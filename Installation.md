## MarIOnette has been tested on Mac, Windows, and Linux. Before installing MarIOnette, you'll need a few pre-requisites.

### Microcontrollers and Hardware:
MarIOnette has been tested on official Arduino, Teensy, and ESP32 microcontrollers. Double-check that your chosen microcontroller is capable of the intended use-case (see Compatibility Page). Knock-offs may or may not work, and I cannot guarantee compatibility of a specific board without testing. However, if a microcontroller has a reliable Serial connection to the computer, there is a high likelihood that it will work with MarIOnette.

**<ins>(Ensure you are using a high-quality cable with data lines to connect your computer to the microcontroller!)</ins>** Many communication issues come down to either a damaged or data-less cable.

This wiki will not dive deep into the electrical engineering of all possible setups. As a general rule of thumb:
- Ensure your grounds are tied together
- Avoid powering actuators and LEDs directly from the microcontroller. Instead use an external power supply, battery bank, or wall-wart adapter
- Use online guides for instructions on wiring specific actuators

### Blender and Arduino Installation (system independent):
1. [Install Blender 3.0](https://www.blender.org/download/) or above. I highly recommend versions 4.2 and higher
2. [Install Arduino IDE 2.0](https://www.arduino.cc/en/software) or above
   - Open Arduino IDE and click on the "Library Manager" tab on the left
   - Install the following libraries by typing them into the search bar and hitting the "Install" button:
      - AccelStepper
      - PWMServo
      - FastLED
      - Dynamixel2Arduino
   - If you are using a Teensy or ESP32 microcontroller, you will likely need to install the board dependencies using the following guides:
      - [Teensy](https://www.pjrc.com/teensy/td_download.html)
      - [ESP32](https://randomnerdtutorials.com/installing-the-esp32-board-in-arduino-ide-windows-instructions/)

### Installation on Mac
1. Download the Marionette.zip file from the [Blender Plugin folder](https://github.com/knee-koh/MarIOnette/tree/main/Blender%20Script), there are two versions depending on which Blender version you have.
2. Open Blender
3. Go to edit > preferences
4. Select "Get Extensions" or Add-ons"
5. Click on the down arrow in the top right of the Preferences window, then "Install from Disk"
6. A browser should pop up. Navigate to the .zip file you downloaded, select it and press "Install from Disk"
7. Confirm MarIOnette is installed by pressing 'N' to bring up the side bar in the viewport

### Installation on Windows
1. Download the Marionette.zip file from the [Blender Plugin folder](https://github.com/knee-koh/MarIOnette/tree/main/Blender%20Script), there are two versions depending on which Blender version you have.
2. **<ins>(IMPORTANT)</ins>** Open Blender as Administrator
3. Go to edit > preferences
4. Select "Get Extensions" or Add-ons"
5. Click on the down arrow in the top right of the Preferences window, then "Install from Disk"
6. A browser should pop up. Navigate to the .zip file you downloaded, select it and press "Install from Disk"
7. To view MarIOnette, press 'N' to bring up the side bar

You should see the [MarIOnette Side Panel](https://github.com/knee-koh/MarIOnette/wiki/MarIOnette-Side-Panel) in your side panel in the top-right of the viewport after pressing 'N'
<img src="https://github.com/knee-koh/MarIOnette/blob/main/Media/Photos/MarIOnetteSidePanel.png" width=25% />