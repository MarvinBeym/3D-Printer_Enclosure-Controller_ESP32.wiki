After you have completed assembling the pcb it is now time to make sure the firmware is installed.\

## Nextion Display setup
Make sure the display is connected to the pcb as it needs 5V to power on.\
Also make sure that you connect RX (Display) to TX (ESP32) and TX (Display) to RX (ESP32).\

Don't connect power just yet.\

then get yourself an sd card. Make sure it is formated as FAT32 and copy the ****NextionDesignerFile.tft**** onto it.\
Unmount the Sd card and insert it into the display.\
Then power on the pcb so that the display gets power.\
The display should go into a mode where you can see a percent value going up. This is the flashing process of the display.\
After it tells you that it is done, remove the sd card and remove power.\
To make sure everything is like it should, power it back on,\
you should now see the boot screen and the interface should be working.\

## Esp32 controller setup
Download the project and compile it yourself.\
This gives you the ability to configure settings.

## Compiling yourself with platform io.
1. Make sure you have VSCode installed
2. Make sure you have Platform io installed.
3. Download the source code from this repository and extract it into a Folder
- Either from the releases tab: https://github.com/MarvinBeym/3D-Printer_Enclosure-Controller_ESP32/releases
- or by cloning the current repo: https://github.com/MarvinBeym/3D-Printer_Enclosure-Controller_ESP32
4. Open VSCode and Go PIO Home -> Open Project
- Select the ESP32 folder from the extraced source code
- Click the button Open "ESP32"
5. Configure to your liking. -> open the file ESP32/src/Configuration.h
6. Now comes the tricky part:
(this will change soon)
- Make sure inside .platform.ini that inside lib_deps 1909 is not commented out (remove #)
- Then compile it. This will download the Nextion library made by Bentley Born
- Then uncomment it. Go into main.cpp and open the #include <Nextion.h> file
- Inside of the Nextion.h file, comment out "USE_SOFTWARE_SERIAL"
- This has to be done.
- If you forget to comment out 1909, as soon as you try to upload/compile it will fail as the comment will be reset.
- Then you can connect your ESP32, again make sure the settings inside .platform.ini are correct (COM port)
- After it is uploaded you can disconnect your ESP32.