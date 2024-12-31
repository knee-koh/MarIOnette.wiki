Here are all the sub-panels inside MarIOnette and an overview of all the settings

## Serial Setup
The Serial Setup sub-panel contains everything you need to connect Blender to your microcontroller. To access all the settings, tick the "Enable Serial" box.

Image of Enable Serial and Disable Serial.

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
- Motor Type: selects the type of actuator for the bone. Depending on the actuator selected, your settings will be different. Please see the dedicated pages for the actuator for more details
- Enable limts:
- Show Value: displays the raw angle value of the bone (from Blender), followed by the Output value being sent to the microcontroller

## RGB LED Setup
The RGB LED Setup sub-panel holds all the information for LEDs

## Output Values

## Cache Panel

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
