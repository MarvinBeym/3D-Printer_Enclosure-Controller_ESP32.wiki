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
You have two options here.

Either use the precompiled firmware.bin\
Or download the project and compile it yourself.\

I recommend downloading the platform io project and compiling/uploading yourself,\
this gives you the ability to configure settings.

## Compiling yourself with platform io.
1. Make sure you have VSCode installed
2. Make sure you have Platform io installed.
3. Download the source code from this repository
- Either from the releases tab: https://github.com/MarvinBeym/3D-Printer_Enclosure-Controller_ESP32/releases
- or by cloning the current repo: https://github.com/MarvinBeym/3D-Printer_Enclosure-Controller_ESP32
4. 
## Precompiled firmware.bin
download the esp32 flash tool from here: https://www.espressif.com/en/support/download/other-tools \
It's under "Flash Download Tools"\
Then follow this tutorial to get it flashed: http://esprtk.wap.sh/tt/t3/flash_bin_file_to_esp32.html