Currently _stm8gal_ has only been tested for some operating systems and USB-UART adapters. However, since only standard COM-port routines are used, it should run without changes under all Windows and POSIX platforms. In any case, below please find a list of tested operating systems, hardware adapters, and STM8 devices. 

***

tested successfully with following operating systems:
- Windows 7 Professional SP1 (USB to UART)
- Windows 8 Professional (USB to UART)
- Windows Vista Home Basic SP2 (USB to UART)
- MacOS X 10.10 and 10.11 (USB to UART)
- Ubuntu 16.04 LTS (USB to UART)
- Raspberry Pi 1+2 Model B running Raspbian Jessie (USB to UART, and UART to UART)
- Raspberry Pi 3 running Raspbian Stretch (USB to UART, UART to UART, and SPI to SPI)

***

tested successfully with following USB<->UART adapter chips:
- [FTD232](http://www.ftdichip.com)
- [PL2303](http://www.prolific.com.tw/US/index.aspx)
- [CP2101](http://www.silabs.com)
- [CH340](http://www.wch.cn)

***

tested successfully with STM8 devices:
- STM8S208MB (custom "[muBoard](https://frosch.piandmore.de/en/pam9/call/public-media/event_media/160611_Vortrag_Interpreter.pdf)")
- STM8AF52AA (custom "[muBoard](https://frosch.piandmore.de/en/pam9/call/public-media/event_media/160611_Vortrag_Interpreter.pdf)")
- STM8S105C6 [STM8S Discovery Board](http://www.st.com/en/evaluation-tools/stm8s-discovery.html)
- STM8L152C6 [STM8L Discovery Board](http://www.st.com/en/evaluation-tools/stm8l-discovery.html)
- STM8AF5288 [STM8A Discovery Board 1](http://www.st.com/en/evaluation-tools/stm8a-discovery.html)
- STM8AL3L68 [STM8A Discovery Board 2](http://www.st.com/en/evaluation-tools/stm8a-discovery.html)

test matrix:

![test matrix](https://github.com/gicking/stm8gal/blob/master/images/test_matrix.png)

Please add to the above lists if you can verify new setups - else please drop me a note with the technical details and the corresponding error message. Thanks a lot in advance! 

