<!--<img src="https://www.radioddity.com/cdn/shop/files/Radioddity_Nodara_Meshtastic_Radio_Blue_Front_Angle_01_resize.webp" width="800">-->
<img width="800" src="https://github.com/user-attachments/assets/2b294673-cc8a-449c-8f83-0abbb2995a90" />

<br>
<br>

* [Compatibility](https://github.com/lyusupov/SoftRF/wiki/Nodara-Edition#compatibility-3)
* [Nodara vs Badge](https://github.com/lyusupov/SoftRF/wiki/Nodara-Edition#nodara-vs-badge)
* [Screen pages](https://github.com/lyusupov/SoftRF/wiki/Nodara-Edition#screen-pages)
* [Disclaimer](https://github.com/lyusupov/SoftRF/wiki/Nodara-Edition#disclaimer)
* [Bill of materials](https://github.com/lyusupov/SoftRF/wiki/Nodara-Edition#bill-of-materials)
    * [Required](https://github.com/lyusupov/SoftRF/wiki/Nodara-Edition#required)
* [Quick start](https://github.com/lyusupov/SoftRF/wiki/Nodara-Edition#quick-start)
* [Settings](https://github.com/lyusupov/SoftRF/wiki/Nodara-Edition#settings)
* [Buttons](https://github.com/lyusupov/SoftRF/wiki/Nodara-Edition#buttons)
* [Bluetooth LE](https://github.com/lyusupov/SoftRF/wiki/Nodara-Edition#bluetooth-le)
* [Two seater](https://github.com/lyusupov/SoftRF/wiki/Nodara-Edition#two-seater)
* [Display care](https://github.com/lyusupov/SoftRF/wiki/Nodara-Edition#display-care)
* [Links](https://github.com/lyusupov/SoftRF/wiki/Nodara-Edition#additional-information-on-radioddity-nodara)
<!-- * [Aircrafts database](https://github.com/lyusupov/SoftRF/wiki/Nodara-Edition#aircrafts-database) -->

<br>

**Nodara Edition** is a variant of [SoftRF](https://github.com/lyusupov/SoftRF) DIY GA proximity awareness device been implemented in a small, lightweight product form factor.

The **Nodara** is a synergy of two leading edge technologies in one miniature unit:
1) [**SoftRF**](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkII) advanced radio, GNSS and air traffic processing core with data stream output, and
2) [**SkyView**](https://github.com/lyusupov/SoftRF/wiki/SkyView-EZ) air traffic visualization engine for an e-Paper display.  

It is supposed to require minimal skills from a user to begin with and gives an opportunity to evaluate if the SoftRF technology is appropriate for your needs.<br>
<br>
The **Nodara Edition** is based on third-party's hardware - [**Radioddity&#174; Nodara**](https://github.com/lyusupov/SoftRF/wiki/Nodara-Edition#required) product, which is available for direct purchase from manufacturer at more or less reasonable price (70+ USD).<br>

The **Radioddity&#174; Nodara** is an example of cutting edge technology. It contains:
* Nordic nRF52840 Low Power MCU ;
* Semtech SX1262 Long Range Low Power RF Transceiver <!--**with TCXO** clock source -->;
* Quectel L76K Low Power GNSS (GPS/GLONASS/BD) Receiver module ;
* GooDisplay® 2.13" SPI e-Paper display ;
* Puya Semiconductor P25Q32 4 Mbytes QSPI flash memory storage

<br>

## Compatibility <sup>1</sup>
Type|Protocol|FLARM|OGN tracker|PilotAware|Skytraxx|SoftRF
---|---|---|---|---|---|---
Radio|FLARM AIR V7|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>|||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_yellow_32.png)</p>|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>
&nbsp;|<p align="center">OGNTP</p>||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>|||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>
&nbsp;|<p align="center">P3I</p>|||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>
&nbsp;|<p align="center">FANET+</p>||||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>
&nbsp;|<p align="center">SRD&nbsp;860<br>ADS-L</p>||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_yellow_32.png)</p>|||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_yellow_32.png)</p>
Data|FLARM NMEA|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>
&nbsp;|Garmin GDL90|||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>
&nbsp;|<p align="center">Dump1090 &nbsp;</p>|||||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>
<!-- &nbsp;|<p align="center">MAVLINK</p>|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>|||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p> -->

<sup>1</sup> - it is necessary for a reader to feel the difference between statement "**compatible**"
and statement "**fully compatible**".<br>
&nbsp;&nbsp;&nbsp;&nbsp; SoftRF implements only a reasonable minimum of the protocols specs.
No "bells and whistles" so far.

<br>

## Nodara vs Badge

Edition|[Badge](https://github.com/lyusupov/SoftRF/wiki/Badge-Edition)&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg)|Nodara&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg)
---|---|---
First appearance|2021|2026
Manufacturer|LilyGO|Radioddity
SoC|Nordic nRF52840|Nordic nRF52840
QSPI flash memory|2 MB|4 MB
sub-1GHz radio|Semtech SX1262|Semtech SX1262
sub-1GHz antenna|external, SMA|external, SMA
NFC antenna|internal, PCB|
Battery|Li-Ion<br>850 mAh- T-Echo<br>2400 mAh - Plus|Li-Ion 2500 mA&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg)
GNSS receiver|HZM AT6558|HZM AT6558
Display|1.54" e-Paper **with backlight**|2.13" e-Paper&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg)
USB|2.0 device|2.0 device
LEDs|`visible` - red, green, blue<br>`obscured` - CHARGE, GNSS PPS|red, green, blue
Buzzer|1 pc.- Plus only|
Sensors|touch<br>air pressure Bosch BME280&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg)<br>_optional_ TDK MPU-9250 IMU<br>_optional_ [TDK ICM-20948 IMU](https://lilygo.cc/products/t-icm-20948)<br>_optional_ [Bosch &nbsp;&nbsp; BHI260 IMU](https://lilygo.cc/products/t-bhi260ap)|
Expansion|[power and GPIO adapter&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg)](https://github.com/lyusupov/SoftRF/wiki/Badge-Edition.-Expansion-module)|
Water and dust<br>resistance||[IP67](https://en.wikipedia.org/wiki/IP_code)&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg)
Certificates|[FCC](https://fccid.io/2ASYE-T-ECHO)&nbsp;&nbsp;[CE](https://cdn.shopify.com/s/files/1/0617/7190/7253/files/T-ECHO-CE.pdf?v=1678678124)|TBD

<br>

## Screen pages

There are four different screens available:
* [Radar](https://github.com/lyusupov/SoftRF/wiki/Badge-Edition.-Screen-pages#radar)
* [Text](https://github.com/lyusupov/SoftRF/wiki/Badge-Edition.-Screen-pages#text)
* [Status](https://github.com/lyusupov/SoftRF/wiki/Badge-Edition.-Screen-pages#status)
* [UTC Clock](https://github.com/lyusupov/SoftRF/wiki/Badge-Edition.-Screen-pages#utc-clock)

You can use [**button A**](https://github.com/lyusupov/SoftRF/wiki/Nodara-Edition#function-button) to switch between these screens.

The screens are better explained on [this page](https://github.com/lyusupov/SoftRF/wiki/Badge-Edition.-Screen-pages).

<br>

![](https://github.com/user-attachments/assets/576504c2-79d1-4ef1-a26b-f2a297656769)|![](https://github.com/user-attachments/assets/235515d0-c06b-4aaf-b16c-79904a023a56)
:---:|:---:
![](https://github.com/user-attachments/assets/053f4bb2-82fc-44d5-82ac-19a1bf66ee23)|![](https://github.com/user-attachments/assets/86957b08-ebcd-41b4-8fc8-5b7b25ccabf6)

<!--![](https://github.com/user-attachments/assets/576504c2-79d1-4ef1-a26b-f2a297656769)|![](https://github.com/user-attachments/assets/235515d0-c06b-4aaf-b16c-79904a023a56)|![](https://github.com/user-attachments/assets/053f4bb2-82fc-44d5-82ac-19a1bf66ee23)|![](https://github.com/user-attachments/assets/86957b08-ebcd-41b4-8fc8-5b7b25ccabf6)
:---:|:---:|:---:|:---:

<img width="600" height="291" alt="Nodara-1" src="https://github.com/user-attachments/assets/86957b08-ebcd-41b4-8fc8-5b7b25ccabf6" />
<img width="600" height="276" alt="Nodara-2" src="https://github.com/user-attachments/assets/053f4bb2-82fc-44d5-82ac-19a1bf66ee23" />
<img width="600" height="298" alt="Nodara-3" src="https://github.com/user-attachments/assets/576504c2-79d1-4ef1-a26b-f2a297656769" />
<img width="600" height="263" alt="Nodara-4" src="https://github.com/user-attachments/assets/235515d0-c06b-4aaf-b16c-79904a023a56" />-->

<br>

## Disclaimer

SoftRF firmware for Nodara Edition is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  

In general a lot of Chinese DIY electronics manufacturers are known to behave this way:
* sometimes they may not apply necessary **Q.C.** before releasing of a product from factory ;
* they may arbitrary change schematics and electronic components from one batch to the next one.

Author of SoftRF firmware:
* will reject any hardware related claims associated with Radioddity&#174; Nodara product. Ask for support from seller or manufacturer ;
* reserves the right to suspend or terminate support of Radioddity&#174; Nodara in the firmware at any time.

For the time being ( Nov'26 ) there were **no** critical hardware issues reported for current version of the Nodara product. However things my change over the time...<br>
If you have issues with bringing up your new Radioddity&#174; Nodara or just not happy with the product - be prepared to execute your Purchase Protection plan.

<br>

## Bill of materials

### Required

Number|Part|Qty|Picture|Source
---|---|---|---|--- 
1|Radioddity&#174;<br>Nodara&nbsp;<sup>2</sup>|1|![](https://www.radioddity.com/cdn/shop/files/Radioddity_Nodara_Meshtastic_Radio_Blue_Front_01_resize.webp)|[Radioddity&nbsp;Store](https://www.radioddity.com/products/radioddity-nodara-meshtastic-radio)

<sup>2</sup> - **868 MHz** variant is applicable for these world regions: **EU**, **RU**, **NZ**, **SA**, **IN** ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **915 MHz** - **US**, **CA**, **AU**, **KR**, **IL**.<br>

<br>


## Quick start

1. follow [these instructions](https://github.com/lyusupov/SoftRF/tree/master/software/firmware/binaries#nrf52840) to install the firmware ;
2. use [instructions for Badge Edition](https://github.com/lyusupov/SoftRF/wiki/Badge-Edition.-Quick-start) to start operating with your delivered **Nodara** device.<br>

<br>

## Settings

[<img src="https://github.com/lyusupov/SoftRF/blob/master/documents/images/SoftRF_Tool-7.jpg" width="600">](https://github.com/lyusupov/SoftRF/wiki/SoftRF-Configuration-Tool)

<!--![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/Handheld-3.jpg)-->
<img width="538" src="https://github.com/user-attachments/assets/7e7c0ba1-ccdf-4d33-9d22-b9c9111d7a28" />

<br>
<br>

Procedure of settings change is explained [on this page](https://github.com/lyusupov/SoftRF/wiki/Badge-settings).

Basic (radio) settings description is located [here](https://github.com/lyusupov/SoftRF/wiki/Settings).<br>
e-Paper UI settings description is located [there](https://github.com/lyusupov/SoftRF/wiki/SkyView-settings).

> [!IMPORTANT]  
> EASA **ADS-L** radio protocols selection is not applicable with current version of **SoftRF Tool** app for Android - use
> * [**SoftRF Configurator**](https://github.com/egzumer/softrf_configurator) app or
> * [**Online Tool**](http://soaringweather.no-ip.info/SoftRF/basic.html) method instead.

If you are an application developer and you think about to add the **Nodara** configuration menu into your software, please, use:
* [C/C++ header file](https://github.com/lyusupov/SoftRF/blob/master/software/app/interface/SoftRF.h) and
* [example of usage](https://github.com/lyusupov/SoftRF/blob/master/software/firmware/source/SkyWatch/NMEAHelper.cpp#L467) (in **SkyWatch**)

<br>

## Buttons

<img src="https://www.radioddity.com/cdn/shop/files/Radioddity_Nodara_Meshtastic_Radio_Blue_Port_Edge_resize.webp" width="400">

### Power button

When unit is in **Off**:<br>
- press and keep holding Power button up to 5 seconds to turn the unit **On**.

When unit is **On**:<br>
- press and keep holding Power button up to 5 seconds to turn the unit **Off**.

### Button A

When unit is **On**:<br>
- press and release button A to cycle between the [**Screen Pages**](https://github.com/lyusupov/SoftRF/wiki/Nodara-Edition#screen-pages)

<br>

## Bluetooth LE

Factory default data output setting is to deliver GNSS and air traffic information over Bluetooth LE in NMEA plain-text format.

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/Badge-24.jpg)

<br>

This data is sufficient for an app _(such as XCSoar)_ to facilitate a **Radar** view: 

<br>

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Badge-13.jpg)

<br>

These Bluetooth LE services are available:
* UART (both HM-10 and Nordic ones)
* Battery
* Bluefruit device information
* OTA firmware update

<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/Badge-26.jpg" height="515" width="300">

<br>
<br>

This is a list of mobile applications that are known good to operate with the **Nodara Edition** over Bluetooth LE:
* [SoftRF Tool](https://github.com/lyusupov/SoftRF/wiki/SoftRF-Configuration-Tool) ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg)
* [SoftRF Configurator](https://github.com/egzumer/softrf_configurator) ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg)
* [XCSoar](https://play.google.com/store/apps/details?id=org.xcsoar)
* [LK8000](https://play.google.com/store/apps/details?id=org.lk8000.beta)
* [Bluefruit Connect](https://play.google.com/store/apps/details?id=com.adafruit.bluefruit.le.connect)
* [nRF Connect for Mobile](https://play.google.com/store/apps/details?id=no.nordicsemi.android.mcp)
* [Serial Bluetooth Terminal](https://play.google.com/store/apps/details?id=de.kai_morich.serial_bluetooth_terminal)
* [FlySkyHy](https://flyskyhy.com/)
* [XCTrack](https://xctrack.org/)
* [Enroute Flight Navigation](https://akaflieg-freiburg.github.io/enroute/)
* [VFRnav](https://vfrnav.com/)
* [SkyTraffic Radar](https://github.com/Adelsdorfer/SkyTraffic_Radar) ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg)

For more information, please, read this [**Bluetooth LE** page](https://github.com/lyusupov/SoftRF/wiki/Badge-Edition.-Bluetooth-LE).

## Two seater

One may consider to use [**SkyView EZ**](https://github.com/lyusupov/SoftRF/wiki/SkyView-EZ) as a second traffic display in a multiple seat aircraft.

<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/Badge-29.jpg" height="543" width="600">

<br>
<br>

Recommended wireless connection method of the **SkyView** to the **Nodara** is: **Bluetooth LE**<br>
This is an example of the [**EZ** settings](https://github.com/lyusupov/SoftRF/wiki/SkyView-settings):

<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/Badge-30.jpg" height="457" width="300">

<br>

> [!IMPORTANT]  
> There is only one active Bluetooth LE connection possible.<br>
> When the [**SkyView EZ**](https://github.com/lyusupov/SoftRF/wiki/SkyView-EZ) is connected to the **Nodara** - you will not be able to use your smartphone app together with the SoftRF unit at the same time.

<br>

<!--## Aircrafts database

The **Nodara Edition** is able to use internal 4 Mbyte flash memory storage to operate with 'Aircrafts Database' ( [OGN DDB](http://wiki.glidernet.org/ddb) ):

<p><img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/Badge-37.jpg" width="300">&nbsp;&nbsp;<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/Badge-38.jpg" width="300"></p>

For details, please, read this [**Aircrafts database** page](https://github.com/lyusupov/SoftRF/wiki/Badge-Edition.-Aircrafts-database)

<br>-->

## Display care

For e-Paper display care recommendations, please, read [this page](https://github.com/lyusupov/SoftRF/wiki/Badge-Edition.-Display-care).

<br>

## Additional information on Radioddity Nodara

1. [User Manual](https://radioddity.s3.amazonaws.com/Radioddity_Nodara_User_Manual_EN_20261014.pdf)


