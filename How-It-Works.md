This page describes the underlying functionality of MarIOnette

## Blender Add-On/Extension
The Blender side of MarIOnette is packaged as an extension and is written in Python. You can un-zip the extension file and open the __init__.py file to see all the underlying code.

Assuming you have an Armature inside Blender, MarIOnette will do the following for each actuator/LED:
- Read the specified Bone angle for the specified actuator
- Convert the angle to the user-specified min and max values
- Split this number into two bytes (in order to save on data transmission)
- Append these two bytes to the output packet

IMAGE OF EXAMPLE PACKET