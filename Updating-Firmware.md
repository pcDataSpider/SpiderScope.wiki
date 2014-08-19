#Updating Firmware

Downloading firmware requires that the board first be put into [[programming mode]]. A simple switch located near the USB port switches between programming mode and normal operation.

After the board is put into programming mode, the simplest option is to use the [Propeller Tool](http://www.parallax.com/downloads/propeller-tool-software) software from Parallax. Download the firmware repository somewhere on your machine. Make sure the device is connected to your machine and is set to programming mode. If you havn't done so already, the Data Spider modules require USB drivers to be installed on your computer to work. The drivers can be found on the [FTDI website](http://www.ftdichip.com/Drivers/VCP.htm). Use the Propeller Tool to load the file "PropDAQ-PWM.spin" onto the device's EEPROM. The propeller tool allows you to download files to either RAM or EEPROM. Make sure to load onto the device's EEPROM. 

After resetting the device back into normal mode, your device should be running he latest Data Spider firmware!