## Usage

_stm8gal_ is a commandline tool without graphical interface (volunteers...?). The application is called from the command line or via shell script using the following syntax:

`stm8gal [-h] [-i interface] [-p port] [-b rate] [-u mode] [-R ch] [-e] [-w infile] [-x] [-v] [-r start stop outfile] [-j] [-q]`

    -h                     print this help
    -i interface           communication interface: 0=UART, 1=SPI via spidev, 2=SPI via Arduino (default: UART)
    -p port                name of communication port (default: list available ports)
    -b rate                communication baudrate in Baud (default: 230400)
    -u mode                UART mode: 0=duplex, 1=1-wire reply, 2=2-wire reply (default: duplex)
    -R ch                  reset STM8: 0=manual, 1=DTR line (RS232), 2=send 'Re5eT!' @ 115.2kBaud, 3=Raspi pin 12, 4=Arduino pin 8 (default: manual)
    -e                     erase P-flash and D-flash prior to upload (default: skip)
    -w infile              upload s19 or intel-hex file to flash (default: skip)
      -x                   don't enable ROM bootloader after upload (default: enable)
      -v                   don't verify code in flash after upload (default: verify)
    -r start stop outfile  read memory range (in hex) to s19 file or table (default: skip)
    -j                     don't jump to flash before exit (default: jump to flash)
    -q                     prompt for <return> prior to exit (default: no prompt)

***

## General Notes

To program via _stm8gal_, communication between PC and STM8 must be possible. On the STM8 side this is via [UART](https://en.wikipedia.org/wiki/UART) or [SPI](https://en.wikipedia.org/wiki/Serial_Peripheral_Interface_Bus), on the PC side this is generally via USB or RS232. Therefore an adapter between the different interfaces is required, e.g. [UM232R](http://de.farnell.com/ftdi/um232r/evaluationskit-usb-uart-ttl-ft232rl/dp/1146036?ost=UM232R). 

Exception is the [Raspberry Pi](https://www.raspberrypi.org) or similar “embedded PCs“ with direct access to UART and SPI pins via the GPIO header. In this case make sure that the voltage levels of STM8 and embedded PC are compatible, e.g. for RasPi with 3.3V pins also supply the STM8 with Vdd=3.3V. The same applies for USB adapters, i.e. never connect a 5V adapter to a STM8 operating at 3.3V or vice versa!

Alternatively an [Arduino](https://www.arduino.cc) can be used to act as a USB<->SPI bridge using a dedicated "gateway software". For the Arduino project and a technical documentation see the Arduino [SPI_bridge](xxx) repository.

Prior to upload the STM8 bootloader needs to be activated via option bytes. For details see the respective STM8 device datasheet. If required, change the option bytes via SWIM debug interface and

  - direct write using proprietary [ST Visual Programmer](http://www.st.com/web/en/catalog/tools/FM147/CL1794/SC961/SS1533/PF210568?s_searchtype=keyword) application by STM (Windows only)

  - uploading and running the STM8 program in subfolder [BSL_activate](https://github.com/gicking/stm8gal/tree/master/BSL_activate) using [stm8flash](https://github.com/vdudouyt/stm8flash) by Valentin Dudouyt (OS SWIM programmer) 

***

## Examples 

##### Program custom [muBoard](https://frosch.piandmore.de/en/pam9/call/public-media/event_media/160611_Vortrag_Interpreter.pdf) via USB with manual reset

1. supply the STM8 board via USB (here using a RasPi). This also establishes the USB<->UART connection via the on-board [FT232](http://www.ftdichip.com/Products/ICs/FT232R.htm) adapter
 
2. note name of serial port, e.g. COM10 (Win) or /dev/ttyUSB0 (Linux). Hint: launching _stm8gal_ without argument lists the available ports

![RasPi2_muBoard_Setup](https://github.com/gicking/stm8gal/blob/master/images/RasPi2_muBoard_USB_Setup.jpg)

3. software usage:

   -`stm8gal -p /dev/ttyUSB0 -w main.ihx`   (RasPi 1+2)
   
   -`stm8gal -p COM10 -w main.ihx`          (Windows)

***

##### Program [STM8S Discovery Board](http://www.st.com/web/en/catalog/tools/FM116/SC959/SS1673/PF247087?s_searchtype=keyword) via UART pins from [Raspberry Pi](https://www.raspberrypi.org/) with reset via GPIO

1. connect the [STM8S Discovery Board](http://www.st.com/web/en/catalog/tools/FM116/SC959/SS1673/PF247087?s_searchtype=keyword) to the [Raspberry Pi](https://www.raspberrypi.org/) in the same sequence as shown below. Notes:
   - configure STM8S Discovery for 3.3V supply to avoid damage to the Raspberry Pi 3.3V GPIOs 
   - STM8 reset via header pin 12 requires [wiringPi installed with user access](Building-the-Software.md)
   - for pinning of the Raspberry Pi GPIO header type "[gpio readall](http://wiringpi.com/the-gpio-utility/)" on the command line, or see e.g. [here](https://pinout.xyz)
 
![RasPi3_Discovery_UART_Setup](https://github.com/gicking/stm8gal/blob/master/images/RasPi3_Discovery_UART_Setup.jpg)
![RasPi_Discovery_UART_connect](https://github.com/gicking/stm8gal/blob/master/images/RasPi_UART_connect.png)

2. software usage:

   -`stm8gal -p /dev/ttyAMA0 -b 57600 -u 2 -w main.ihx -R 3`   (RasPi 1+2)
   
   -`stm8gal -p /dev/serial0 -b 57600 -u 2 -w main.ihx -R 3`   (RasPi 3)

***

##### Program [STM8S Discovery Board](http://www.st.com/web/en/catalog/tools/FM116/SC959/SS1673/PF247087?s_searchtype=keyword) via SPI pins from [Raspberry Pi](https://www.raspberrypi.org/) using spidev with reset via GPIO:

1. connect the [STM8S Discovery Board](http://www.st.com/web/en/catalog/tools/FM116/SC959/SS1673/PF247087?s_searchtype=keyword) to the [Raspberry Pi](https://www.raspberrypi.org/) in the same sequence as shown below. Notes:
   - configure STM8S Discovery for 3.3V supply to avoid damage to the Raspberry Pi 3.3V GPIOs 
   - STM8 reset via header pin 12 requires [wiringPi installed with user access](Building-the-Software.md)
   - for pinning of the Raspberry Pi GPIO header type "[gpio readall](http://wiringpi.com/the-gpio-utility/)" on the command line, or see e.g. [here](https://pinout.xyz)
 
![RasPi3_Discovery_SPI_Setup](https://github.com/gicking/stm8gal/blob/master/images/RasPi3_Discovery_SPI_Setup.jpg)
![RasPi_Discovery_SPI_connect](https://github.com/gicking/stm8gal/blob/master/images/RasPi_SPI_connect.png)

2. software usage:

   -`stm8gal -i 1 -p /dev/spidev0.0 -w main.ihx -R 3`

***---------------------------

- program custom [muBoard](https://frosch.piandmore.de/en/pam9/call/public-media/event_media/160611_Vortrag_Interpreter.pdf) from Linux workstation via USB with manual reset. Note: board contains [FT232](http://www.ftdichip.com/Products/ICs/FT232R.htm) USB<->UART converter:

  -`stm8gal -p /dev/ttyUSB0 -w main.ihx`

program STM8S `[muBoard](https://frosch.piandmore.de/en/pam9/call/public-media/event_media/160611_Vortrag_Interpreter.pdf)` from Raspberry Pi or Linux workstation via USB with reset via command:

  -`stm8gal -p /dev/ttyUSB0 -w main.ihx -R 2`

- program STM8S `[muBoard](https://frosch.piandmore.de/en/pam9/call/public-media/event_media/160611_Vortrag_Interpreter.pdf)` from Windows via USB with reset via DTR:

  -`stm8gal.exe -p COM10 -w main.ihx -Q -R 1`

- memory dump STM8S `[muBoard](https://frosch.piandmore.de/en/pam9/call/public-media/event_media/160611_Vortrag_Interpreter.pdf)` to Motorola-S19 file on Linux workstation via USB with manual reset:

  -`stm8gal -p /dev/ttyUSB0 -r 0x8000 0x8FFF dump.s19`

- memory dump STM8S `[muBoard](https://frosch.piandmore.de/en/pam9/call/public-media/event_media/160611_Vortrag_Interpreter.pdf)` to plain textfile on Linux workstation via USB with manual reset:

  -`stm8gal -p /dev/ttyUSB0 -r 0x8000 0x8FFF dump.txt`


*Notes:*

- Windows commandline ('cmd') requires a path on a mounted drive, i.e. path to the tool has to start with 'C:\', 'D:\' or similar. So either copy the tool to a mounted drive or use 'connect network drive' to assign a drive letter. This limitation does not apply to POSIX operating systems

- access to a serial port may be prohibited under Linux. To grant access rights see [here](https://bugs.launchpad.net/ubuntu/+source/gtkterm/+bug/949597)

- for direct GPIO, SPI or UART access under Raspbian see [Building-the-Software](https://github.com/gicking/stm8gal/wiki/Building-the-Software))


*Notes:*

- for unknown reasons SPI verify after write does not work (READ only returns ACK) -> verify is disabled for SPI

- on RasPi 3 and SPI via spidev works reliably only up to 250kBaud


