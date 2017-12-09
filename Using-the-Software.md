_stm8gal_ is a commandline tool without graphical interface (yet). The application is called from the command line or via shell script using the following syntax:

`stm8gal [-h] [-p port] [-b rate] [-u mode] [-R ch] [-e] [-w infile] [-x] [-v] [-r start stop outfile] [-j] [-Q] [-q] [-V]`

    -h                     print this help
    -p port                name of communication port (default: list available ports)
    -b rate                communication baudrate in Baud (default: 230400)
    -u mode                UART mode: 0=duplex, 1=1-wire reply, 2=2-wire reply (default: duplex)
    -R ch                  reset STM8: 1=DTR line (RS232), 2=send 'Re5eT!' @ 115.2kBaud, 3=connector pin 12 (Raspi) (default: no reset)
    -e                     erase P-flash and D-flash prior to upload (default: skip)
    -w infile              upload s19 or intel-hex file to flash (default: skip)
      -x                   don't enable ROM bootloader after upload (default: enable)
      -v                   don't verify code in flash after upload (default: verify)
    -r start stop outfile  read memory range (in hex) to s19 file or table (default: skip)
    -j                     don't jump to flash before exit (default: jump to flash)
    -Q                     don't prompt for <return> prior to bootloader entry (default: prompt)
    -q                     prompt for <return> prior to exit (default: no prompt)
    -V                     verbose output

*Examples:* 

- program STM8S Discovery Board via UART pins from Raspberry Pi with reset via GPIO (see [hardware setup](https://github.com/gicking/stm8gal/wiki/Hardware-Setup)):

  -`stm8gal -p /dev/ttyAMA0 -b 57600 -u 2 -w main.hex -R 3 -Q`   (RasPi 1+2)
  
  -`stm8gal -p /dev/serial0 -b 57600 -u 2 -w main.hex -R 3 -Q`   (RasPi 3)

- program STM8S `[muBoard](https://frosch.piandmore.de/en/pam9/call/public-media/event_media/160611_Vortrag_Interpreter.pdf)` from Raspberry Pi or Linux workstation via USB with manual reset:

  -`stm8gal -p /dev/ttyUSB0 -w main.hex`

- program STM8S `[muBoard](https://frosch.piandmore.de/en/pam9/call/public-media/event_media/160611_Vortrag_Interpreter.pdf)` from Raspberry Pi or Linux workstation via USB with reset via command:

  -`stm8gal -p /dev/ttyUSB0 -w main.hex -R 2 -Q`

- program STM8S `[muBoard](https://frosch.piandmore.de/en/pam9/call/public-media/event_media/160611_Vortrag_Interpreter.pdf)` from Windows via USB with reset via DTR:

  -`stm8gal.exe -p COM10 -w main.hex -Q -R 1`

- memory dump STM8S `[muBoard](https://frosch.piandmore.de/en/pam9/call/public-media/event_media/160611_Vortrag_Interpreter.pdf)` to Motorola-S19 file on Linux workstation via USB with manual reset and verbose output:

  -`stm8gal -p /dev/ttyUSB0 -r 0x8000 0x8FFF dump.s19 -Q -V`

- memory dump STM8S `[muBoard](https://frosch.piandmore.de/en/pam9/call/public-media/event_media/160611_Vortrag_Interpreter.pdf)` to plain textfile on Linux workstation via USB with manual reset and verbose output:

  -`stm8gal -p /dev/ttyUSB0 -r 0x8000 0x8FFF dump.txt -Q -V`


*Notes:*

- Windows commandline ('cmd') requires a path on a mounted drive, i.e. path to the tool has to start with 'C:\', 'D:\' or similar. So either copy the tool to a mounted drive or use 'connect network drive' to assign a drive letter. This limitation does not apply to POSIX operating systems

- access to a serial port may be prohibited under Linux. To grant access rights see [here](https://bugs.launchpad.net/ubuntu/+source/gtkterm/+bug/949597)

- access to GPIO pins under Raspbian requires user to be member of group gpio (sudo usermod -a -G gpio $(whoami))

