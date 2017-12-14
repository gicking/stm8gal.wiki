# Welcome to the _stm8gal_ Wiki!

## License / Disclaimer
- _stm8gal_ and it's source code is distributed under the Apache License Version 2.0 (see [License](https://github.com/gicking/stm8gal/blob/master/LICENSE))

- exception is some RAM code, which is required for flash programming. This code is available on the [STM Homepage](http://www.st.com/web/catalog/tools/FM147/CL1794/SC1807/SS1754/PF258008). All rights to this RAM code remain with STM. 

## Overview
_stm8gal_ is an application for programming or reading out [STM8](http://www.st.com/en/microcontrollers/stm8-8-bit-mcus.html) memory using the built-in ROM bootloader (BSL) via UART or SPI interface. It is compatible with Windows, MacOS X and Linux, including Raspbian. For a list of tested configurations see [supported platforms](https://github.com/gicking/stm8gal/wiki/Supported-Platforms).

Note: [_stm8gal_](https://github.com/gicking/stm8gal) replaces the [_STM8_serial_flasher_](https://github.com/gicking/STM8_serial_flasher). The latter was renamed after a [proposal by Philipp Krause](https://github.com/gicking/STM8_serial_flasher/issues/10)

Tools with similar functionality for the UART interface are:
- [_Flash Loader Demonstrator (UM0462)_](http://www.st.com/content/st_com/en/products/development-tools/software-development-tools/stm8-software-development-tools/stm8-programmers/flasher-stm8.html) by STM (Windows only)
- [_stm8flasher_](http://sourceforge.net/p/oggstreamer/stm8flasher) by ottinger (Windows & Linux)
- [_stm-serial-flasher_](https://github.com/Gamadril/stm-serial-flasher) by gamadril (Chrome)

**Notes:**

- this tool has been tested only for a few STM8 devices (see [supported platforms](https://github.com/gicking/stm8gal/wiki/Supported-Platforms)). Theoretically it should work for all STM8 devices with bootloader, especially since STM8AF, STLUX, STNRG and STM8SPLNB seem to be test variants of the STM8S, and STM8AL and STM8T seem to be test variants of the STM8L. But this has not been tested, so any feedback is highly appreciated!

- the popular [STM8S Discovery](http://www.st.com/web/en/catalog/tools/FM116/SC959/SS1673/PF247087?s_searchtype=keyword) and [STM8L Discovery](http://www.st.com/web/en/catalog/tools/FM116/SC959/SS1532/PF250636?s_searchtype=keyword) boards connect to a standard PC via SWIM (=debug) interface, so a separate adapter is required to connect to the respective STM8 UART or SPI pins. For examples see [hardware setup](https://github.com/gicking/stm8gal/wiki/Hardware-Setup) or this [tutorial](http://colecovision.eu/stm8/STM8L-DISCOVERY%20Serial.shtml).

- the [Raspberry Pi](https://www.raspberrypi.org), and other “embedded PCs“ with access to UART and SPI pins, allow a direct connection to the respective STM8 pins. For an example setup see page [hardware setup](https://github.com/gicking/stm8gal/wiki/Hardware-Setup).

- when directly connecting GPIO pins, pay special attention to compatible voltage levels, e.g. **never** connect a 5V adapter to 3.3V STM8 pins ore vice versa!

- the STM8 ROM bootloader (=BSL) must be enables for uploading new code 

  - for virgin devices (i.e. flash erased) the BSL is automatically enabled 

  - for other devices the BSL can be re-enabled 

    - with the free [ST Visual Programmer](http://www.st.com/content/st_com/en/products/development-tools/software-development-tools/stm8-software-development-tools/stm8-programmers/stvp-stm8.html) (Windows only) by STM

    - by uploading and running the STM8 program in subfolder [BSL_activate](https://github.com/gicking/stm8gal/tree/master/BSL_activate) using [stm8flash](https://github.com/vdudouyt/stm8flash) by Valentin Dudouyt (programmer via SWIM interface)

  - _stm8gal_ by default activates the BSL after upload (see page [usage](https://github.com/gicking/stm8gal/wiki/Using-the-Software)) 

- the BSL can be entered only within 1s after reset. Reset can be triggered manually (reset button), via DTR (requires connection of DTR to STM8 RST pin), or via Raspberry Pi header pin 12 (see page [hardware setup](https://github.com/gicking/stm8gal/wiki/Hardware-Setup))

- bootloader programming via UART, SPI or CAN is supported by most STM8 devices. However, not all devices support each interface. A full description of the bootloaders can be found in [UM0560](http://www.st.com/st-web-ui/static/active/en/resource/technical/document/user_manual/CD00201192.pdf), including an overview of STM8 devices with respective bootloader mode:

![STM8 BSL Modes](https://github.com/gicking/stm8gal/blob/master/images/BSL_Modes.png)

- the UART "reply" mode supports single-wire interfaces like LIN or ISO9141. It requires a "Rx echo" for each sent byte. Reply mode with dual wires therefore requires  _stm8gal_ to echo each received byte individually, which results in very low upload speed.

- the STM32 uses a very similar bootloader protocol, so adapting the flasher tool for STM32 should be straightforward. However, I have no board available, but please feel free to go ahead...

See other Wiki pages for instructions on [building](https://github.com/gicking/stm8gal/wiki/Building-the-Software), [hardware setup](https://github.com/gicking/stm8gal/wiki/Hardware-Setup), and [using](https://github.com/gicking/stm8gal/wiki/Using-the-Software) the software. Have fun! ![:-)](http://fun.resplace.net/Emoticons/LOLLaughingOutLoad/LOL.gif)
