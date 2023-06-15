The 'GNSS Access' firmware utility gives an opportunity to establish a communication session to the T-Beam Core's built-in GNSS module as if it were directly connected to a PC. This approach opens an access to the GNSS module by the genuine software provided by manufacturer for diagnostic and configuration purpose.

The 'GNSS Access' firmware:
1. provides USB VCOM port for a PC ;
2. provides a proper UART connection to the built-in U-blox or Quectel GNSS module ;
3. forwards serial data from the GNSS to USB and back ;
4. keeps UART baud rate setting in sync with USB VCOM baud rate setting.

### Default settings

Factory default baud rate setting for both U-blox M10S and Quectel L76K is **9600** bps.

### Instructions

1. Download an appropriate version of 'GNSS Access' firmware from [this location](https://github.com/lyusupov/SoftRF/tree/master/software/firmware/binaries/ESP32S3/GNSS_access) ;

2. Connect T-Beam Supreme (or Core only) to a Windows PC by means of a USB cable ;

3. Install the UF2 firmware file by 'drag-and-drop' method. Use [these instructions](https://github.com/lyusupov/SoftRF/tree/master/software/firmware/binaries#esp32-s3) as an example ;

4. Wait until this message will come up ;

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Prime3-26.jpg)

5. Download [**U-Center** software](https://www.u-blox.com/en/product/u-center) for U-Blox M10S or [**GnssToolKit3**](https://github.com/zxcwhale/GnssToolKit3-binaries/releases) for Quectel L76K ;

6. Follow the genuine manufacturer software manuals to troubleshoot your issues.

<br>

This is an illustration of a session with U-blox **U-Center**

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Prime3-25.jpg)

<br>

and this is the one with **GnssToolKit3** <sup>1</sup>

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Prime3-27.jpg)

<sup>1</sup> - **GnssToolKit3** may not enable DTR signal necessary for the T-Beam to initiate serial data output over USB. Use a known good application (like Putty or u-Center, ...) to open the COM port first , close it, then re-open the same port with **GnssToolKit3** application at this time.
