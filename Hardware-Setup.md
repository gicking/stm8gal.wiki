To program via _stm8gal_, serial communication between PC and STM8 must be possible. On the STM8 side this is via a UART, on the PC side this is generally via USB or RS232. Therefore an adapter between the different interfaces is required, e.g. [UM232R](http://de.farnell.com/ftdi/um232r/evaluationskit-usb-uart-ttl-ft232rl/dp/1146036?ost=UM232R). 

Exception is the [Raspberry Pi](https://www.raspberrypi.org) or similar “embedded PCs“ with direct access to UART pins at the GPIO connector. In this case make sure that the voltage levels of STM8 and embedded PC are compatible, e.g. for RasPi operate the STM8 with Vdd=3.3V, or never connect a 5V adapter to a STM8 operating at 3.3V.

# STM8 Boards with USB/RS232 to UART adapter:

example: [Raspberry Pi B model 2](https://www.raspberrypi.org/) and custom STM8S board ("muBoard"):

![RasPi2_muBoard_Setup](https://github.com/gicking/stm8gal/blob/master/images/RasPi2_muBoard_Setup.jpg)

1. supply the STM8 board, here via USB
 
2. connect board via USB/RS232 to PC and note name of COM port, e.g. COM10 (Win) or /dev/ttyUSB0 (Debian). Hint: launching _stm8gal_ without argument lists all available ports

3. if required, activate the STM8 boot loader

  - with the free [ST Visual Programmer](http://www.st.com/web/en/catalog/tools/FM147/CL1794/SC961/SS1533/PF210568?s_searchtype=keyword) application (Windows only) by STM

  - by uploading and running the STM8 program in subfolder [BSL_activate](https://github.com/gicking/stm8gal/tree/master/BSL_activate) using [stm8flash](https://github.com/vdudouyt/stm8flash) by Valentin Dudouyt (programmer via SWIM interface)

4. program the STM8 via _stm8gal_ application as described on page [usage](https://github.com/gicking/stm8gal/wiki/Using-the-Software). Hint: the Makefile in subfolder [BSL_activate](https://github.com/gicking/stm8gal/tree/master/BSL_activate) contains an example how to flash at the bottom

***


# STM8 Boards with direct UART to UART connection:

example: Raspberry Pi B model 2 and [STM8S Discovery Board](http://www.st.com/web/en/catalog/tools/FM116/SC959/SS1673/PF247087?s_searchtype=keyword):

![RasPi2_Discovery_Setup](https://github.com/gicking/stm8gal/blob/master/images/RasPi2_Discovery_Setup.jpg)

1. connect the [STM8S Discovery Board](http://www.st.com/web/en/catalog/tools/FM116/SC959/SS1673/PF247087?s_searchtype=keyword) to the [Raspberry Pi](https://www.raspberrypi.org/) in the same sequence as shown below. Notes:

  - automatic reset via GPIO18 pin requires "sudo" permissions

  - for pinning of Raspberry Pi GPIO connector see e.g. [here](http://www.element14.com/community/servlet/JiveServlet/previewBody/73950-102-4-309126/GPIO_Pi2.png). The relevant pins are identical for models 1 and 2.

![RasPi_Discovery_Connect](https://github.com/gicking/stm8gal/blob/master/images/connect.png)

2. if required, activate the STM8 boot loader

  - with the free [ST Visual Programmer](http://www.st.com/web/en/catalog/tools/FM147/CL1794/SC961/SS1533/PF210568?s_searchtype=keyword) application (Windows only) by STM

  - by uploading and running the STM8 program in subfolder [BSL_activate](https://github.com/gicking/stm8gal/tree/master/BSL_activate) using [stm8flash](https://github.com/vdudouyt/stm8flash) by Valentin Dudouyt (programmer via SWIM interface)

3. program the STM8 via _stm8gal_ application as described on page [usage](https://github.com/gicking/stm8gal/wiki/Using-the-Software). Hint: the Makefile in subfolder [BSL_activate](https://github.com/gicking/stm8gal/tree/master/BSL_activate) contains an example how to flash at the bottom

## Notes:

- the BSL can be entered only within 1s after reset. Reset can be triggered manually (reset button), via DTR (requires connection of DTR to STM8 RST pin), or via Raspberry Pi pin GPIO18

- for direct pin connections, e.g. from Raspberry Pi or a USB<->UART adapter, please assert compatible voltage levels to avoid hardware damage 
