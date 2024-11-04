To modify the blimp firmware, first you must remove the vehicle from the balloon. The battery can be removed to prevent motors from turning on while on the table, as the ESP32S3 can be powered from the USB connection. First, download the [Arduino Lab for MicroPython IDE](https://labs.arduino.cc/en/labs/micropython). This IDE is in early development, but is currently the simplest and most consistent platform available. 

1. Once installed, open the program and connect the ESP32S3 using the USB-C Cable and open the connection menu in the top left of the IDE.

Clicking on the new connection that pops up, you should now be connected to the vehicle.

2. Next, select the file icon in the top right of the IDE. This menu allows you to access the onboard filesystem of the blimp, and any downloaded files on your computer. The blimp should contain a main.py file and a config.py file.

3. Finally, to change the pins for the motors, modify one of the three values in the config.py file. While not recommended, it is possible to edit the main.py file for advanced users interested in the program. 

Once the changes are made to each file, simply click the save icon and disconnect from the board by clicking the top left icon. The board has now been modified and is ready to be reattached to the balloon.

4. In the event that the ESP32S3 is unresponsive and may be corrupted, try the following [guide to reflash MicroPython](https://wiki.seeedstudio.com/xiao_esp32s3_with_micropython/), or contact Caeden Taylor at caedtayl@iu.edu for a new ESP32S3 or additional help.