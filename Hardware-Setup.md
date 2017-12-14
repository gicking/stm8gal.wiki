To program via _stm8gal_, communication between PC and STM8 must be possible. On the STM8 side this is via [UART](https://en.wikipedia.org/wiki/UART) or [SPI](https://en.wikipedia.org/wiki/Serial_Peripheral_Interface_Bus), on the PC side this is generally via USB or RS232. Therefore an adapter between the different interfaces is required, e.g. [UM232R](http://de.farnell.com/ftdi/um232r/evaluationskit-usb-uart-ttl-ft232rl/dp/1146036?ost=UM232R). 

Exception is the [Raspberry Pi](https://www.raspberrypi.org) or similar “embedded PCs“ with direct access to UART and SPI pins via the GPIO header. In this case make sure that the voltage levels of STM8 and embedded PC are compatible, e.g. for RasPi with 3.3V pins also supply the STM8 with Vdd=3.3V. The same applies for USB adapters, i.e. never connect a 5V adapter to a STM8 operating at 3.3V or vice versa!

Prior to upload the STM8 bootloader needs to be activated via option bytes. If required, activate the STM8 bootloader

  - with the free [ST Visual Programmer](http://www.st.com/web/en/catalog/tools/FM147/CL1794/SC961/SS1533/PF210568?s_searchtype=keyword) application by STM (Windows only)

  - by uploading and running the STM8 program in subfolder [BSL_activate](https://github.com/gicking/stm8gal/tree/master/BSL_activate) using [stm8flash](https://github.com/vdudouyt/stm8flash) by Valentin Dudouyt (programmer via SWIM interface). 


***

# Via USB-UART adapter:

example: [Raspberry Pi B model 2](https://www.raspberrypi.org/) and custom STM8S board ("[muBoard](https://frosch.piandmore.de/en/pam9/call/public-media/event_media/160611_Vortrag_Interpreter.pdf)") with built-in USB-UART adapter:

![RasPi2_muBoard_Setup](https://github.com/gicking/stm8gal/blob/master/images/RasPi2_muBoard_USB_Setup.jpg)

1. supply the STM8 board, here via USB
 
2. connect board via USB/RS232 to PC and note name of COM port, e.g. COM10 (Win) or /dev/ttyUSB0 (Debian). Hint: launching _stm8gal_ without argument lists the available ports

3. program the STM8 via _stm8gal_ application as described on page [usage](https://github.com/gicking/stm8gal/wiki/Using-the-Software). Hint: the Makefile in subfolder [BSL_activate](https://github.com/gicking/stm8gal/tree/master/BSL_activate) contains an example how to flash at the bottom


***

# Via direct UART to UART connection:

example: [Raspberry Pi 3](https://www.raspberrypi.org/) and [STM8S Discovery Board](http://www.st.com/web/en/catalog/tools/FM116/SC959/SS1673/PF247087?s_searchtype=keyword):

![RasPi3_Discovery_UART_Setup](https://github.com/gicking/stm8gal/blob/master/images/RasPi3_Discovery_UART_Setup.jpg)

1. supply the STM8 board with 3.3V, here via GPIO header (see below)
 
2. connect the [STM8S Discovery Board](http://www.st.com/web/en/catalog/tools/FM116/SC959/SS1673/PF247087?s_searchtype=keyword) to the [Raspberry Pi](https://www.raspberrypi.org/) in the same sequence as shown below. Notes:

  - configure STM8S Discovery for 3.3V supply to avoid damage to the Raspberry Pi 3.3V GPIOs 

  - STM8 reset via header pin 12 requires [wiringPi installed with user access](https://github.com/gicking/stm8gal/wiki/Building-the-Software.md)

  - for pinning of the Raspberry Pi GPIO header type "[gpio readall](http://wiringpi.com/the-gpio-utility/)" on the command line, or see e.g. [here](https://pinout.xyz)

![RasPi_Discovery_UART_connect](https://github.com/gicking/stm8gal/blob/master/images/RasPi_UART_connect.png)

3. program the STM8 via _stm8gal_ application as described on page [usage](https://github.com/gicking/stm8gal/wiki/Using-the-Software). Hint: the Makefile in subfolder [BSL_activate](https://github.com/gicking/stm8gal/tree/master/BSL_activate) contains an example how to flash at the bottom

## Notes:

- the BSL can be entered only within 1s after reset. Reset can be triggered manually (reset button), via DTR (requires connection of DTR to STM8 RST pin), or via Raspberry Pi header pin 12

- for direct pin connections, e.g. from Raspberry Pi or a USB adapters, please assert compatible voltage levels to avoid hardware damage 


***

# Via direct SPI to SPI connection (using spidev library):

example: [Raspberry Pi 3](https://www.raspberrypi.org/) and [STM8S Discovery Board](http://www.st.com/web/en/catalog/tools/FM116/SC959/SS1673/PF247087?s_searchtype=keyword):

![RasPi3_Discovery_SPI_Setup](https://github.com/gicking/stm8gal/blob/master/images/RasPi3_Discovery_SPI_Setup.jpg)

1. supply the STM8 board with 3.3V, here via GPIO header (see below)
 
2. connect the [STM8S Discovery Board](http://www.st.com/web/en/catalog/tools/FM116/SC959/SS1673/PF247087?s_searchtype=keyword) to the [Raspberry Pi](https://www.raspberrypi.org/) in the same sequence as shown below. Notes:

  - configure STM8S Discovery for 3.3V supply to avoid damage to the Raspberry Pi 3.3V GPIOs 

  - STM8 reset via header pin 12 requires [wiringPi installed with user access](https://github.com/gicking/stm8gal/wiki/Building-the-Software.md)

  - for pinning of the Raspberry Pi GPIO header type "[gpio readall](http://wiringpi.com/the-gpio-utility/)" on the command line, or see e.g. [here](https://pinout.xyz)

![RasPi_Discovery_UART_connect](https://github.com/gicking/stm8gal/blob/master/images/RasPi_SPI_connect.png)

3. program the STM8 via _stm8gal_ application as described on page [usage](https://github.com/gicking/stm8gal/wiki/Using-the-Software)

## Notes:

- the BSL can be entered only within 1s after reset. Reset can be triggered manually (reset button), via DTR (requires connection of DTR to STM8 RST pin), or via Raspberry Pi header pin 12

- for direct pin connections, e.g. from Raspberry Pi or a USB adapters, please assert compatible voltage levels to avoid hardware damage 
