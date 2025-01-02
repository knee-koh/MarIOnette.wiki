Here are all the sub-panels inside MarIOnette and an overview of all the settings
IMAGE OF SIDE PANEL

## Serial Setup
The Serial Setup sub-panel contains everything you need to connect Blender to your microcontroller. To access all the settings, tick the "Enable Serial" box.

IMAGES OF ENABLE AND DISABLE SERIAL

Once enabled, you gain access to a few settings and buttons:
- Serial Port: select the microcontroller that's connected to your computer. This will have a different name depending on your OS
picture of serial port dropdown
- Baud Rate: the speed at which Blender will communicate with the microcontroller. This should match the Baud Rate of the Microcontroller, so do not change the Baud rate after generating Arduino code in the "Sync" Panel
- Connect: connects to the microcontroller and begins transmitting data
- Disconnect: disconnects from the microcontroller
- Send one packet: connects to the microcontroller, sends data for the current frame in the viewport, and then disconnects

## Actuator Setup
The Actuator Setup Panel holds all the information for your actuators
- Actuator List: lets you add, remove, select, and sort actuators
  - Use the + to add an actuator and - to remove it. Use the up and down buttons to sort the actuators in any order you prefer
- Name: the name of the selected actuator
- Armature: the armature rig that MarIOnette will read angle positions from
- Toggle bone axes: displays or hides the x, y, and z axes for all the bones inside the selected armature. This is helpful in determining the axis of rotation chosen below
- Select Bone: the name of the bone that will rotate
- Select Angle: the angle of rotation that MarIOnette will read from
- Unlock/lock bone axes: after selecting an angle of rotation, you may wish to lock the other angles of rotation for that bone so when you move the bone in 3D space, it will only rotate in one degree of freedom
- Motor Type: selects the type of actuator for the bone. Depending on the actuator selected, your settings will be different. Please see the dedicated pages for the actuator for more details:
  - [Servo](https://github.com/knee-koh/MarIOnette/wiki/Servo-Setup): a motor that can move to a preset position
  - [PWM](https://github.com/knee-koh/MarIOnette/wiki/PWM-Setup): a varying value that can control a standard brushed DC motor in one direction at varying speeds (with additional driving circuitry)
  - [ON/OFF](https://github.com/knee-koh/MarIOnette/wiki/ON-OFF-Setup): as described. This is either a high or low signal to drive things like solenoids (with additional driving circuitry)
  - [Bi-Directional PWM](https://github.com/knee-koh/MarIOnette/wiki/Bi%E2%80%90Directional-PWM-Setup): this relies on an additional motor driver in order to control the direction and speed of a standard brushed DC motor
  - [Stepper](https://github.com/knee-koh/MarIOnette/wiki/Stepper-Setup): controls Stepper motors (with a driver) through STEP and DIR signals
  - [Dynamixel](https://github.com/knee-koh/MarIOnette/wiki/Dynamixel-Setup): an indexable smart servo motor with lots of varieties and features. Can be controlled with additional drive circuitry
  - [LewanSoul Bus Servo](https://github.com/knee-koh/MarIOnette/wiki/LewanSoul-Bus-Servo-Setup): an indexable smart servo motor with lots of features. Can be controlled with additional drive circuitry

- Enable Limits: this acts as a safety net in case the Blender rig sends values that might damage your hardware. It will cap the limits of the actuator inside the Arduino to a specific range, since Blender rigs can be easily manipulated to produce undesired values
- Show Value: displays the raw angle value of the bone (from Blender), followed by the Output value being sent to the microcontroller

## RGB LED Setup
The RGB LED Setup sub-panel holds all the information for LEDs
The Actuator Setup Panel holds all the information for your actuators
- RGB LED List: lets you add, remove, select, and sort actuators
  - Use the + to add a LED and - to remove it. Use the up and down buttons to sort the LEDs in any order you prefer
- Name: the name of the selected LED or strip
- Select LED Type: choose the type of LED or strip you are using. Depending on the option selected, your settings will be different. Please see the dedicated pages for each LED type for more details:
  - [Neopixel](https://github.com/knee-koh/MarIOnette/wiki/Neopixel-Setup): Indexable LEDs that can be daisy-chained
  - [Dotstar](https://github.com/knee-koh/MarIOnette/wiki/Dotstar-Setup): Indexable LEDs that can be daisy-chained and have much higher refresh rates than Neopixels
  - [Single Color](https://github.com/knee-koh/MarIOnette/wiki/Single-Color-Setup): single LED connected to a pin

## Output Values
This panel displays all the output values being evaluated and sent to the microcontroller for debugging purposes.

## Cache Panel
This panel allows you to save your Blender animation to a file or directly to microcontroller memory so it can be played back without the need to connect to a computer. See the Cache Setup Page for more details and information

- File Name: the name of the animation to save. For SD card animations, limit the file length to under 7 characters (no spaces allowed).
- File Location: select the location to store the file (if SD card animation is selected)
- Start Frame: the first frame of the animation
- End Frame: the final frame of the animation
- Enable SD Card: this saves a file locally on your computer, which you can then transfer to an SD card to be connected to your microcontroller. If this is not enabled, MarIOnette will output the animation to the animations.h file when the "Cache File" button is pressed. If enabled, you will see the following options:
  - Use Internal SD Card: for microcontrollers with an internal SD card slot (Teensy 3.5, 3.6, and 4.1). If not enabled, MarIOnette will use SPI to connect to an external SD card reader module, and you must select a CS pin:
    - CS Pin: the CS pin for connecting to an external SD card module
- File size: shows an estimated file size, in bytes
- Write Cache Header Line: if SD Card is enabled, this writes a line with the animation details at the beginning of the file
- Cache file: begins going frame-by-frame and outputting the animation file
  - You will see a progress percentage during this process, which you can interrupt at any time by pressing the "Stop" button
- Use Cache File: this forces MarIOnette to read from a local file on your Hard Drive. This is useful if you have many actuators and LEDs, because MarIOnette will not have to evaluate the IK and LED values for each frame. Instead, it will read from a file, thus improving viewport performance
  - Select Cache File: lets you choose the local file to read from

## Sync Panel
The Sync Panel generates Arduino code based on the configuration of the Serial, Actuator, and LED sub-panels. 

- Microcontroller: select the microcontroller you wish to use
- Folder Name (text box): type the name of the project, using underscores instead of spaces
- Location: click the folder icon to select a location to save the code to
- Generate button: click this to generate the code

Here is a brief overview of how MarIOnette generates code:
- If there is no project folder in the selected location, it will generate a new folder. If the folder already exists, it skips this step
- MarIOnette will download a template .ino file from the github and paste its contents into a new .ino file with the specified Folder Name
- MarIOnette will dynamically generate a config.h file with all the libraries, actuators, and LEDs being automatically filled based on the selected microcontroller and actuator/led setup
- Finally, MarIOnette will create an animations.h file (if it doesn't already exist) so locally stored animations can be supported
