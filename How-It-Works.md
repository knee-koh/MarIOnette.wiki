This page describes the underlying functionality of MarIOnette at a high-ish level

## Blender Add-On/Extension
The Blender side of MarIOnette is packaged as an extension and is written in Python. You can un-zip the extension file and open the __init__.py file to see all the underlying code. Inside the side panel, users set up actuators, LEDs, and their microcontroller configuration. MarIOnette will store these values internally and retain them if the user saves the Blender file.

The microcontroller requires code to run, specific to all the actuator and LED types, so MarIOnette dynamically generates this code:
- If there is no project folder in the selected location, it will generate a new folder. 
  - If the folder already exists, it skips this step
- MarIOnette will download a template .ino file from the github and paste its contents into a new .ino file with the specified Folder Name
- MarIOnette will dynamically generate a config.h file with all the libraries, actuators, and LEDs being automatically filled based on the selected microcontroller and actuator/led setup
- Finally, MarIOnette will create an animations.h file (if it doesn't already exist) so locally stored animations can be supported

The user then must upload this generated code to their microcontroller.

When connected to a microcontroller over Serial, MarIOnette will do the following for each actuator/LED:
- Read the specified Bone angle for the specified actuator
- Convert the angle to the user-specified min and max values
- Split this number into two bytes (in order to save on data transmission). For LEDs, it sends a single byte per channel
- Append these two bytes to the output packet
- Sends the packet to the Arduino over Serial

The Arduino then reads in the packet:
- It re-combines the two bytes per actuator, and sets its values based on the actuator type
- For LEDs, it reads a single byte per LED and sets values based on the LED type

IMAGE OF EXAMPLE PACKET

