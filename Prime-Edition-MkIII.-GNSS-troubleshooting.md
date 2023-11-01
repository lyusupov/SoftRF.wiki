The 'GNSS Access' firmware utility gives an opportunity to establish a communication session to a built-in GNSS module as if it were directly connected to a PC. This approach opens an access to the GNSS module by the genuine software provided by manufacturer for diagnostic and configuration purpose.

There following [**SoftRF Editions**](https://github.com/lyusupov/SoftRF#models) are supported by the 'GNSS Access' firmware:
- [**Prime Mark III**](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkIII)
- [**Ham**](https://github.com/lyusupov/SoftRF/wiki/Ham-Edition)
- [**Midi**](https://github.com/lyusupov/SoftRF/wiki/Midi-Edition)

The 'GNSS Access' firmware:
1. provides USB VCOM port for a PC ;
2. provides a proper UART connection to the built-in U-blox, Quectel or UniCore GNSS module ;
3. forwards serial data from the GNSS to USB and back ;
4. keeps UART baud rate setting in sync with USB VCOM baud rate setting.

### Default settings

Factory default baud rate setting:

Model|GNSS|bps
---|---|--- 
[**Prime 3**](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkIII)|U-blox M10S|<p align="center">9600</p>
[**Prime 3**](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkIII) or [**Ham**](https://github.com/lyusupov/SoftRF/wiki/Ham-Edition)|Quectel L76K|<p align="center">9600</p> 
[**Midi**](https://github.com/lyusupov/SoftRF/wiki/Midi-Edition)|UniCore UC6580|<p align="center">115200</p> 

### Instructions

1. Download an appropriate version of 'GNSS Access' firmware from [this location](https://github.com/lyusupov/SoftRF/tree/master/software/firmware/binaries/ESP32S3/GNSS_access) ;

2. Connect T-Beam Supreme (or Core only) to a Windows PC by means of a USB cable ;

3. Install the UF2 firmware file by 'drag-and-drop' method. Use [these instructions](https://github.com/lyusupov/SoftRF/tree/master/software/firmware/binaries#esp32-s3) as an example ;

4. Wait until this message will come up ;

[**Prime Mark III**](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkIII) or [**Ham Edition**](https://github.com/lyusupov/SoftRF/wiki/Ham-Edition)

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Prime3-26.jpg)

[**Midi Edition**](https://github.com/lyusupov/SoftRF/wiki/Midi-Edition)

<img src="https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/midi-4.jpg" width="600">

<br>
<br>

5. Download an appropriate application software ;

GNSS|Application
---|--- 
U-blox M10S|[**U-Center** software](https://www.u-blox.com/en/product/u-center)
Quectel L76K|[**GnssToolKit3**](https://github.com/zxcwhale/GnssToolKit3-binaries/releases)
UniCore UC6580|[**UPrecise**](https://en.unicorecomm.com/download?id=4#tab)

6. Follow the genuine manufacturer software manuals to troubleshoot your issues.

<br>

This is an illustration of session with U-blox **U-Center**

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Prime3-25.jpg)

<br>

This is the one with **GnssToolKit3** <sup>1</sup>

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Prime3-27.jpg)

<sup>1</sup> - **GnssToolKit3** may not enable DTR signal necessary for the T-Beam to initiate serial data output over USB. Use a known good application (like Putty or u-Center, ...) to open the COM port first , close it, then re-open the same port with **GnssToolKit3** application at this time.

And this is an illustration of **UPrecise** session

<img src="https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/midi-3.jpg" width="800">
