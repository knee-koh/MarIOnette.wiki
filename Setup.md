## MarIOnette has been tested on Mac, Windows, and Linux. Before installing MarIOnette, you'll need a few pre-requisites.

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

IMAGE
You should see the MarIOnette tab in your side panel in the top-left of the viewport after pressing 'N'