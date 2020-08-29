After you have completed assembling the pcb it is now time to make sure the firmware is installed.\

Make sure the display is connected to the pcb as it needs 5V to power on.\
Also make sure that you connect RX (Display) to TX (ESP32) and TX (Display) to RX (ESP32).\

Don't connect power just yet\

then get yourself an sd card. Make sure it is formated as FAT32 and copy the ****NextionDesignerFile.tft**** onto it.\
Unmount the Sd card and insert it into the display.\
Then power on the pcb so that the display gets power.\
The display should go into a mode where you can see a percent value going up. This is the flashing process of the display.\
After it tells you that it is done, remove the sd card and remove power.\
To make sure everything is like it should, power it back on, you should now see the boot screen and the interface should be working.\