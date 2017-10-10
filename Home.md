# Welcome to the _stm8gal_ Wiki!

## License / Disclaimer
- _stm8gal_ and it's source code is distributed under the Apache License Version 2.0 (see [License](https://github.com/gicking/stm8gal/blob/master/LICENSE))

- exception is some RAM code, which is required for flash programming. This code is available on the [STM Homepage](http://www.st.com/web/catalog/tools/FM147/CL1794/SC1807/SS1754/PF258008). All rights to this RAM code remain with STM. 

## Overview
_stm8gal_ is an application for programming or reading out the STM8 microcontroller using the built-in ROM bootloader (BSL) via RS232/USB, or UART interface. It is compatible with Windows, MacOS X and all flavours of Linux, including Raspbian. For a list of tested configurations see [supported platforms](https://github.com/gicking/stm8gal/wiki/Supported-Platforms).

Note: [_stm8gal_](https://github.com/gicking/stm8gal) is identical to [_STM8_serial_flasher_](https://github.com/gicking/STM8_serial_flasher). It was only renamed after a [proposal by Philipp Krause](https://github.com/gicking/STM8_serial_flasher/issues/10)

Tools with similar functionality are:
- [_Flash Loader Demonstrator (UM0462)_](http://www.st.com/content/st_com/en/products/development-tools/software-development-tools/stm8-software-development-tools/stm8-programmers/flasher-stm8.html) by STM (Windows only)
- [_stm8flasher_](http://sourceforge.net/p/oggstreamer/stm8flasher) by ottinger (Windows & Linux)
- [_stm-serial-flasher_](https://github.com/Gamadril/stm-serial-flasher) by gamadril (Chrome)

**Notes:**

- this tool has been tested only for a few devices (see [supported platforms](https://github.com/gicking/stm8gal/wiki/Supported-Platforms)). Theoretically it should work for all STM8 devices, especially since STM8AF, STLUX, STNRG, STM8SPLNB are mere test variants of STM8S. And STM8AL, STM8T are test variants of STM8L. But, as said, this has not been tested, so any feedback is highly appreciated!

- the popular [STM8S Discovery](http://www.st.com/web/en/catalog/tools/FM116/SC959/SS1673/PF247087?s_searchtype=keyword) and [STM8L Discovery](http://www.st.com/web/en/catalog/tools/FM116/SC959/SS1532/PF250636?s_searchtype=keyword) boards connect to the PC via SWIM (=debug) interface, so a separate USB-UART adapter is required to connect to the respective UART pins directly. For an example see [hardware setup](https://github.com/gicking/stm8gal/wiki/Hardware-Setup).

- exception is the [Raspberry Pi](https://www.raspberrypi.org) or similar “embedded PCs“ with direct access to UART pins at the GPIO connector. For hardware setup see page [hardware setup](https://github.com/gicking/stm8gal/wiki/Hardware-Setup).

- when directly connecting IO pins, pay special attention to compatible voltage levels, e.g. **never** connect a 5V adapter to 3.3V STM8 pins ore vice versa!

- the STM8 ROM bootloader (=BSL) must be enables for uploading new code 

  - for virgin devices (i.e. flash erased) the BSL is automatically enabled 

  - for other devices the BSL can be re-enabled 

    - with the free [ST Visual Programmer](http://www.st.com/web/en/catalog/tools/FM147/CL1794/SC961/SS1533/PF210568?s_searchtype=keyword) application (Windows only) by STM

    - by uploading and running the STM8 program in subfolder [BSL_activate](https://github.com/gicking/stm8gal/tree/master/BSL_activate) using [stm8flash](https://github.com/vdudouyt/stm8flash) by Valentin Dudouyt (programmer via SWIM interface)

  - _stm8gal_ by default activates the BSL after upload (see page [usage](https://github.com/gicking/stm8gal/wiki/Using-the-Software)) 

- the BSL can be entered only within 1s after reset. Reset can be triggered manually (reset button), via DTR (requires connection of DTR to STM8 RST pin), or via Raspberry Pi pin GPIO18 (see page [hardware setup](https://github.com/gicking/stm8gal/wiki/Hardware-Setup))

- the BSL is supported by most STM8 UARTs. However, some operate in "reply mode", which require a "Rx echo" for each sent byte. This mode is implemented to support single-wire interfaces like LIN or ISO9141.

  - for an overview of STM8 devices and UART modes see the [BSL reference](http://www.st.com/st-web-ui/static/active/en/resource/technical/document/user_manual/CD00201192.pdf)

  - in case of dual wires (as shown in [hardware setup](https://github.com/gicking/stm8gal/wiki/Hardware-Setup)), _stm8gal_ has to echo each received byte individually, which leads to a much lower upload speed. For options see page [usage](https://github.com/gicking/stm8gal/wiki/Using-the-Software)

- for a full BSL documentation see [UM0560](http://www.st.com/st-web-ui/static/active/en/resource/technical/document/user_manual/CD00201192.pdf) by STM. The STM32 uses a very similar communication protocol, so adapting the flasher tool for STM32 should be straightforward. However, I have no board available, but please feel free to go ahead...

See other Wiki pages for instructions on [building](https://github.com/gicking/stm8gal/wiki/Building-the-Software), [hardware setup](https://github.com/gicking/stm8gal/wiki/Hardware-Setup), and [using](https://github.com/gicking/stm8gal/wiki/Using-the-Software) the software. Have fun! ![:-)](http://fun.resplace.net/Emoticons/LOLLaughingOutLoad/LOL.gif)
