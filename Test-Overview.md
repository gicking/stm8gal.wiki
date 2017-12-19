_stm8gal_ has only been tested for some operating systems and limited hardware. However, since only standard COM-port routines are used, it should run without changes under all Windows and POSIX platforms. In any case, below please find a list of tested operating systems, hardware adapters, and STM8 devices. 

***

tested successfully for following combinations:
- Windows 7 Professional SP1
  - [FTD232](http://www.ftdichip.com) USB<->UART adapter
  - [PL2303](http://www.prolific.com.tw/US/index.aspx) USB<->UART adapter
  - [CP2101](http://www.silabs.com) USB<->UART adapter
  - [CH340](http://www.wch.cn) USB<->UART adapter
  - [Arduino USB<->SPI bridge](xxx)
- Windows 8 Professional
  - [FTD232](http://www.ftdichip.com) USB<->UART adapter
  - [PL2303](http://www.prolific.com.tw/US/index.aspx) USB<->UART adapter
  - [CP2101](http://www.silabs.com) USB<->UART adapter
  - [CH340](http://www.wch.cn) USB<->UART adapter
  - [Arduino USB<->SPI bridge](xxx)
- Windows Vista Home Basic SP2
  - [FTD232](http://www.ftdichip.com) USB<->UART adapter
  - [PL2303](http://www.prolific.com.tw/US/index.aspx) USB<->UART adapter
  - [CP2101](http://www.silabs.com) USB<->UART adapter
  - [CH340](http://www.wch.cn) USB<->UART adapter
  - [Arduino USB<->SPI bridge](xxx)
- MacOS X 10.10 and 10.11
  - [FTD232](http://www.ftdichip.com) USB<->UART adapter
  - [PL2303](http://www.prolific.com.tw/US/index.aspx) USB<->UART adapter
  - [CP2101](http://www.silabs.com) USB<->UART adapter
  - [CH340](http://www.wch.cn) USB<->UART adapter
  - [Arduino USB<->SPI bridge](xxx)
- Ubuntu 16.04 LTS
  - [FTD232](http://www.ftdichip.com) USB<->UART adapter
  - [PL2303](http://www.prolific.com.tw/US/index.aspx) USB<->UART adapter
  - [CP2101](http://www.silabs.com) USB<->UART adapter
  - [CH340](http://www.wch.cn) USB<->UART adapter
  - [Arduino USB<->SPI bridge](xxx)
- Raspberry Pi 1+2 Model B running Raspbian Jessie
  - [FTD232](http://www.ftdichip.com) USB<->UART adapter
  - [PL2303](http://www.prolific.com.tw/US/index.aspx) USB<->UART adapter
  - [CP2101](http://www.silabs.com) USB<->UART adapter
  - [CH340](http://www.wch.cn) USB<->UART adapter
  - direct UART<->UART via GPIO header 
  - [Arduino USB<->SPI bridge](xxx)
- Raspberry Pi 3 running Raspbian Stretch
  - [FTD232](http://www.ftdichip.com) USB<->UART adapter
  - [PL2303](http://www.prolific.com.tw/US/index.aspx) USB<->UART adapter
  - [CP2101](http://www.silabs.com) USB<->UART adapter
  - [CH340](http://www.wch.cn) USB<->UART adapter
  - direct UART<->UART via GPIO header 
  - direct SPI<->SPI via GPIO header and spidev library
  - [Arduino USB<->SPI bridge](xxx)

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

