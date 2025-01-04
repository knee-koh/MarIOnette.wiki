This page will guide you through the setup process of an ON/OFF actuator (pneumatic, solenoid, or motor driven at a constant speed)

<img src="https://github.com/knee-koh/MarIOnette/blob/main/Media/Photos/ONOFFSetupPanel.png" width=50% />

## Description of Settings
- PWM Pin: the physical pin the PWM signal will be sent to
- Min bone angle from 0: the lower bound of the bone rotation in degrees. If using Euler angles, Blender will overflow past -180 degrees back to 0, so typically the smallest value is -179 degrees
- Max bone angle from 0: the upper bound of the bone rotation in degrees. If using Euler angles, Blender will overflow past 180 degrees back to 0, so typically the smallest value is 179 degrees
- Min motor value from 0: the lower bound value to be sent to the microcontroller. Because we are sending an unsigned 16-bit integer, the lowest possible value is 0
- Max motor value from 0: the upper bound value to be sent to the microcontroller. Because we are sending an unsigned 16-bit integer, the highest possible value is 65535. Practically, the microcontroller will simply toggle the pin to a "High" state if anything reads greater than 0, so any value will work here

## Typical ON/OFF Setup
1. Connect your ON/OFF device to the microcontroller ([here is an example using a MOSFET and a DC brushed motor](https://projecthub.arduino.cc/ejshea/connecting-an-n-channel-mosfet-6a7325)).
2. Select the ON/OFF pin inside MarIOnette
3. Generate the code inside the Sync panel:
   - Name the Arduino file and selecting a location on your computer
   - Press "Sync"
   - Open the .ino file that was generated with Arduino IDE
   - Upload the code to your microcontroller
4. Inside Blender, Enable Serial in the Serial panel
5. Use the dropdown in the Serial panel to select your serial port
6. Before pressing "Connect", ensure the motor will not move and cause damage!
7. Once connected, adjust the values for the servo until the rotation of the bone matches the speed at which you want the motor to move

See the Feature [Showcase Demo](https://github.com/knee-koh/MarIOnette/tree/main/Examples/Feature%20Showcase%20Demo/Blender%20Files) to see how an LED is driven with an ON/OFF signal as a rigging and setup template.

