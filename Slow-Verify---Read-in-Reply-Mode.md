The _stm8gal_ verify is via reading back the memory content and comparing it with the PC memory image. 

However, reading back memory via a 2-wire interface (i.e. Rx and Tx via separate lines) and in "UART reply mode" is **extremely** slow. This is caused by a few ms USB latency for each byte which has to echoed (individually) by the PC. 

Measured times for write/read 32kB of data (2-wire, 115.2kBaud, different UART modes, PC under Linux 18.04):
* CH340G USB<->TTL converter:
  * duplex mode: write 12.3s, read back 7.8s
  * reply mode: write 4.7s, read back **74.8s**
* FT232R USB<->TTL converter:
  * duplex mode: write 16.4s, read back 9.4s
  * reply mode: write 16.4s, read back **530s**

Detailed timing depends on PC USB drivers, but a small USB latency seems unavoidable. For example measured CH340G latency is only 2.3ms, which adds up to >1min for reading 32kB  