![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Handheld-4.jpg)

<br>

* [Compatibility](https://github.com/lyusupov/SoftRF/wiki/Handheld-Edition#compatibility-3)
* [Certificates](https://github.com/lyusupov/SoftRF/wiki/Handheld-Edition#certificates)
* [Handheld vs Badge](https://github.com/lyusupov/SoftRF/wiki/Handheld-Edition#handheld-vs-badge)
* [Screen pages](https://github.com/lyusupov/SoftRF/wiki/Handheld-Edition#screen-pages)
* [Disclaimer](https://github.com/lyusupov/SoftRF/wiki/Handheld-Edition#disclaimer)
* [Bill of materials](https://github.com/lyusupov/SoftRF/wiki/Handheld-Edition#bill-of-materials)
    * [Required](https://github.com/lyusupov/SoftRF/wiki/Handheld-Edition#required)
    * [Optional](https://github.com/lyusupov/SoftRF/wiki/Handheld-Edition#optional)
* [Quick start](https://github.com/lyusupov/SoftRF/wiki/Handheld-Edition#quick-start)
* [Settings](https://github.com/lyusupov/SoftRF/wiki/Handheld-Edition#settings)
* [Knob](https://github.com/lyusupov/SoftRF/wiki/Handheld-Edition#knob)
* [Buttons](https://github.com/lyusupov/SoftRF/wiki/Handheld-Edition#buttons)
* [GNSS switch](https://github.com/lyusupov/SoftRF/wiki/Handheld-Edition#gnss-switch)
* [LEDs](https://github.com/lyusupov/SoftRF/wiki/Handheld-Edition#leds)
* [Buzzer](https://github.com/lyusupov/SoftRF/wiki/Handheld-Edition#buzzer)
* [Bluetooth LE](https://github.com/lyusupov/SoftRF/wiki/Handheld-Edition#bluetooth-le)
* [Two seater](https://github.com/lyusupov/SoftRF/wiki/Handheld-Edition#two-seater)
* [Aircrafts database](https://github.com/lyusupov/SoftRF/wiki/Handheld-Edition#aircrafts-database)
* [Battery life](https://github.com/lyusupov/SoftRF/wiki/Handheld-Edition#battery-life)
* [Display care](https://github.com/lyusupov/SoftRF/wiki/Handheld-Edition#display-care)
* [Links](https://github.com/lyusupov/SoftRF/wiki/Handheld-Edition#additional-information-on-thinknode-m1)
* [Troubleshooting](https://github.com/lyusupov/SoftRF/wiki/Handheld-Edition#troubleshooting)

<br>

**Handheld Edition** is a variant of [SoftRF](https://github.com/lyusupov/SoftRF) DIY GA proximity awareness device been implemented in a small, lightweight product form factor.

The **Handheld** is a synergy of two leading edge technologies in one miniature unit:
1) [**SoftRF**](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkII) advanced radio, GNSS and air traffic processing core with data stream output, and
2) [**SkyView**](https://github.com/lyusupov/SoftRF/wiki/SkyView-EZ) air traffic visualization engine for an e-Paper display.  

It is supposed to require minimal skills from a user to begin with and gives an opportunity to evaluate if the SoftRF technology is appropriate for your needs.<br>
<br>
The **Handheld** is based on third-party's hardware - [**Elecrow&#174; ThinkNode M1**](https://github.com/lyusupov/SoftRF/wiki/Handheld-Edition#required) product, which is available for direct purchase from manufacturer at more or less reasonable price (50+ USD).<br>

**ThinkNode M1** is:
* a multipurpose ,
* DIY-friendly ,
* low power ,
* lightweight

\- LoRaWAN GNSS assets tracker product.<br>
<br>
The **ThinkNode M1** is an example of cutting edge technology. It contains:
* Nordic nRF52840 Low Power MCU ;
* Semtech SX1262 Long Range Low Power RF Transceiver <!--**with TCXO** clock source -->;
* Quectel L76K Low Power GNSS (GPS/GLONASS/BD) Receiver module ;
* GooDisplay® 1.54" SPI e-Paper display with backlight;
* Macronix MX25R1635F 2 Mbytes QSPI flash memory storage

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Handheld-2.jpg)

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

## Certificates

**Elecrow&#174; ThinkNode M1** has the following certificates of compliance :

* (EU) CE : [VERIFICATION OF CONFORMITY](https://www.elecrow.com/download/product/ILM13205D/CE_Report.zip)
* (US) FCC ID : [2BDNA-TNMS-ELE](https://device.report/fccid/2BDNATNMSELE) , [REPORT](https://www.elecrow.com/download/product/ILM13205D/FCC_Report.zip)

It means that this device is approved by corresponding agencies for:
- land use and
- with genuine factory firmware.

## Handheld vs Badge

This is a picture of [**Badge**](https://github.com/lyusupov/SoftRF/wiki/Badge-Edition) and **Handheld** Editions, side by side.

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Handheld-5.jpg)

<br>
<br>

Edition|[Badge](https://github.com/lyusupov/SoftRF/wiki/Badge-Edition)&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg)|Handheld &nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg)
---|---|---
First appearance|2021|2025
Manufacturer|LilyGO|Elecrow
SoC|Nordic nRF52840|Nordic nRF52840
QSPI flash memory|2 MB|2 MB
sub-1GHz radio|Semtech SX1262|Semtech SX1262
sub-1GHz antenna|external, SMA|external, **RP**-SMA
NFC antenna|internal, PCB|
Battery|Li-Ion 850 mAh|Li-Ion 1200 mAh&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg)
GNSS receiver|HZM AT6558|HZM AT6558
Display|1.54" e-Paper with backlight|1.54" e-Paper with backlight
USB|2.0 device|2.0 device
LED|`visible` - red, green, blue<br>`obscured` - CHARGE, GNSS PPS|red, blue
Buzzer||1 pc.&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg)
Sensors|touch<br>air pressure Bosch BME280&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg)<br>_optional_ TDK MPU-9250 IMU<br>_optional_ [TDK ICM-20948 IMU](https://lilygo.cc/products/t-icm-20948)<br>_optional_ [Bosch &nbsp;&nbsp; BHI260 IMU](https://lilygo.cc/products/t-bhi260ap)|
Expansion|[power and GPIO adapter&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg)](https://github.com/lyusupov/SoftRF/wiki/Badge-Edition.-Expansion-module)|
Certificates|[FCC](https://fccid.io/2ASYE-T-ECHO)&nbsp;&nbsp;[CE](https://cdn.shopify.com/s/files/1/0617/7190/7253/files/T-ECHO-CE.pdf?v=1678678124)|[FCC&nbsp;CE](https://github.com/lyusupov/SoftRF/wiki/Handheld-Edition#certificates)

<br>

## Screen pages

There are four different screens available:
* [Radar](https://github.com/lyusupov/SoftRF/wiki/Badge-Edition.-Screen-pages#radar)
* [Text](https://github.com/lyusupov/SoftRF/wiki/Badge-Edition.-Screen-pages#text)
* [Status](https://github.com/lyusupov/SoftRF/wiki/Badge-Edition.-Screen-pages#status)
* [UTC Clock](https://github.com/lyusupov/SoftRF/wiki/Badge-Edition.-Screen-pages#utc-clock)

You can use [Function button](https://github.com/lyusupov/SoftRF/wiki/Handheld-Edition#function-button) to switch between these screens.

The screens are better explained on [this page](https://github.com/lyusupov/SoftRF/wiki/Badge-Edition.-Screen-pages).

<br>

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Badge-5.jpg)|![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Badge-6.jpg)|![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Badge-8.jpg)|![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Badge-7.jpg)
:---:|:---:|:---:|:---:

<br>

## Disclaimer

SoftRF firmware for Handheld Edition is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  

In general a lot of Chinese DIY electronics manufacturers are known to behave this way:
* sometimes they may not apply necessary **Q.C.** before releasing of a product from factory ;
* they may arbitrary change schematics and electronic components from one batch to the next one.

Author of SoftRF firmware:
* will reject any hardware related claims associated with Elecrow&#174; ThinkNode M1 product. Ask for support from seller or manufacturer ;
* reserves the right to suspend or terminate support of Elecrow&#174; ThinkNode M1 in the firmware at any time.

For the time being ( Apr'25 ) there were **no** critical hardware issues reported for current version of the ThinkNode M1 product. However things my change over the time...<br>
If you have issues with bringing up your new Elecrow&#174; ThinkNode M1 or just not happy with the product - be prepared to execute your Purchase Protection plan.

## Bill of materials

### Required

Number|Part|Qty|Picture|Source
---|---|---|---|--- 
1|Elecrow&#174;<br>ThinkNode M1&nbsp;<sup>2</sup>|1|![](https://www.elecrow.com/wiki/assets/images/ThinkNode-M1_Transceiver_Device%28Meshtastic%29_Power_By_nRF52840/ThinkNode-M1-A.webp)|[AliExpress 1](https://s.click.aliexpress.com/e/_om4b5P3)&nbsp;[2](https://s.click.aliexpress.com/e/_ol0ZFFT)<br>[Elecrow&nbsp;Store](https://www.elecrow.com/thinknode-m1-meshtastic-lora-signal-transceiver-powered-by-nrf52840-with-154-screen-support-gps.html)

<sup>2</sup> - **868 MHz** variant is applicable for these world regions: **EU**, **RU**, **NZ**, **SA**, **IN** ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **915 MHz** - **US**, **CA**, **AU**, **KR**, **IL**.<br>

<br>

### Optional

Number|Part|Qty|Picture|Source
---|---|---|---|---
2|LilyGO&#174; T-Dongle|1|![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/bom/t-dongle-3.jpg)|[AliExpress](https://s.click.aliexpress.com/e/_AEPlEb)
3|ST-LINK V2 adapter <sup>3</sup>|1|![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/t-watch-lora-2.jpg)|[AliExpress](https://s.click.aliexpress.com/e/_9GLP8Y)


<sup>3</sup> - ST-LINK V2 is able to operate with 3.3V logic levels only. For 1.8V logic levels - you should consider to use genuine SEGGER J-LINK or similar equipment.

<!--1|868 MHz SMA dipole antenna&nbsp;<sup>3</sup>|1|![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/bom/ant_868_1.jpg)|[AliExpress](https://www.aliexpress.com/item/32811191641.html)
2|Antenna <br>868 MHz <sup>3</sup>|1|![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/bom/ant_868_2.jpg)|[AliExpress](https://www.aliexpress.com/item/32879401562.html)
3|Antenna <br>868 MHz <sup>3</sup>|1|![](https://github.com/lyusupov/SoftRF/blob/master/documents/images/bom/ant1.jpg)|[EBay](http://www.ebay.com/itm/868mhz-antenna-868-mhz-WHIP-ANTENNA-Ham-Radio-long-range-transceiver-RF-Solution-/262595176897)<br>[AliExpress 1](https://www.aliexpress.com/item/868MHz-whip-wireless-antenna-RF-Solution-antenna-SMA-Male-1pcs/32811207766.html)&nbsp;[2](https://www.aliexpress.com/item/Antenna-868-Mhz-3dbi-Rubber-antenna-with-SMA-Plug-straight-connector/1553321879.html)-->
<!--<sup>3</sup> - **868 MHz** variant is applicable for these world regions: **EU**, **RU**, **NZ**, **SA**, **IN** ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **915 MHz** - **US**, **CA**, **AU**, **IL**, **KR**.<br>-->

<br>

## Quick start

1. follow [these instructions](https://github.com/lyusupov/SoftRF/tree/master/software/firmware/binaries#nrf52840) to install the firmware ;
2. use [instructions for Badge Edition](https://github.com/lyusupov/SoftRF/wiki/Badge-Edition.-Quick-start) to start operating with your delivered **Handheld** device.<br>

<br>

## Settings

[<img src="https://github.com/lyusupov/SoftRF/blob/master/documents/images/SoftRF_Tool-7.jpg" width="600" height="444">](https://github.com/lyusupov/SoftRF/wiki/SoftRF-Configuration-Tool)

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/Handheld-3.jpg)

Procedure of settings change is explained [on this page](https://github.com/lyusupov/SoftRF/wiki/Badge-settings).

Basic (radio) settings description is located [here](https://github.com/lyusupov/SoftRF/wiki/Settings).<br>
e-Paper UI settings description is located [there](https://github.com/lyusupov/SoftRF/wiki/SkyView-settings).

> [!IMPORTANT]  
> EASA **ADS-L** radio protocols selection is not applicable with current version of **SoftRF Tool** app for Android - use
> * [**SoftRF Configurator**](https://github.com/egzumer/softrf_configurator) app or
> * [**Online Tool**](http://soaringweather.no-ip.info/SoftRF/basic.html) method instead.

If you are an application developer and you think about to add the **Handheld** configuration menu into your software, please, use:
* [C/C++ header file](https://github.com/lyusupov/SoftRF/blob/master/software/app/interface/SoftRF.h) and
* [example of usage](https://github.com/lyusupov/SoftRF/blob/master/software/firmware/source/SkyWatch/NMEAHelper.cpp#L467) (in **SkyWatch**)

## Knob

The knob has two features:
1) it connects or disconnects battery terminal(s) to turn the device `On` or `Off`
2) it helps to adjust brightness of e-Paper display backlight

> [!IMPORTANT]  
> When you've turned the device `Off`  by the knob and then turn it `On` afterwards, please, be aware that:<br>
> 1. `real time clock` (RTC) data will be cleared. UTC time will remain unset until very first positive GNSS fix<br>
> 2. expect to wait an extended time _(also known as **cold start** time)_ to get very first GNSS fix

<br>

## Buttons

<img src="https://github.com/user-attachments/assets/c7447e9c-2c0f-44e8-8726-244c20145d87" width="800">

<br>
<br>

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Handheld-6.jpg)

<br>

### Function button

When unit is in **Sleep**:<br>
- press and release Function button to turn the unit **On**.

<!--
> [!IMPORTANT]
> The button press may not wake the **Handheld** device up from sleep if the main battery is deeply discharged. It is recommended to charge it up for at least one hour by a USB charger, then retry.
-->

When unit is **On**:<br>
- press and release Function button to cycle between display view modes, or
- press and release Function button 2 times to toggle display backlight On/Off, or
- press and keep holding Function button for 2-3 seconds to put the unit into **Sleep**.

### Page button

- **Radar** view - cycle between zoom levels <br>
- **Text** view &nbsp;&nbsp; - cycle between aircraft info pages <br>

### Reset button

- press and release reset button one time to restart the SoftRF unit, or
- press and release reset button 2 times to proceed into [firmware download mode](https://github.com/lyusupov/SoftRF/tree/master/software/firmware/binaries#nrf52840).

## GNSS switch

The switch controls power supply for built-in GNSS receiver component.

> [!WARNING]  
> SoftRF firmware will not operate properly when the GNSS feature is turned OFF.<br>
> Please, make sure that the switch is in ON position all the time.

## LEDs

When unit is **On**:<br>

* steady red LED indicates unit power on status ;
* flashing red LED indicates low battery charge level.

When unit is **Off**:<br>

* red LED indicates charging status.

## Buzzer

The buzzer makes a four-tone sound at boot time to indicate completion of initialization sequence.<br>

It plays a short melody at very first GNSS fix. A positive GNSS fix is required to start transmitting of radio packets and to decode received ones properly.

When air traffic situation needs attention from a pilot - the **Handheld** makes one tone beep.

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

This is a list of mobile applications that are known good to operate with the **Handheld Edition** over Bluetooth LE:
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

Recommended wireless connection method of the **SkyView** to the **Handheld** is: **Bluetooth LE**<br>
This is an example of the [**EZ** settings](https://github.com/lyusupov/SoftRF/wiki/SkyView-settings):

<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/Badge-30.jpg" height="457" width="300">

<br>

> [!IMPORTANT]  
> There is only one active Bluetooth LE connection possible.<br>
> When the [**SkyView EZ**](https://github.com/lyusupov/SoftRF/wiki/SkyView-EZ) is connected to the **Handheld** - you will not be able to use your smartphone app together with the SoftRF unit at the same time.

<br>

## Aircrafts database

The **Handheld Edition** is able to use internal 2 Mbyte flash memory storage to operate with 'Aircrafts Database' ( [OGN DDB](http://wiki.glidernet.org/ddb) ):

<p><img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/Badge-37.jpg" width="300">&nbsp;&nbsp;<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/Badge-38.jpg" width="300"></p>

For details, please, read this [**Aircrafts database** page](https://github.com/lyusupov/SoftRF/wiki/Badge-Edition.-Aircrafts-database)

<br>

## Battery life

Current consumption from 3.7 Volt battery:

Mode|Average current
---|--- 
Active<br>backlight OFF|<p align="center">60 mA</p>
Active<br>backlight FULL|<p align="center">95 mA</p>
Sleep|<p align="center">0.3 mA</p> 
Off|<p align="center">0 mA</p> 

Operating time from a full charge depends on your actual battery capacity.

<br>

## Display care

For e-Paper display care recommendations, please, read [this page](https://github.com/lyusupov/SoftRF/wiki/Badge-Edition.-Display-care).

<br>

## Additional information on ThinkNode M1

1. [Elecrow&#174; ThinkNode M1 Wiki](https://www.elecrow.com/wiki/ThinkNode-M1_Transceiver_Device%28Meshtastic%29_Power_By_nRF52840.html)
2. [Elecrow&#174; M1 video on YouTube](https://www.youtube.com/watch?v=WhwvBd2Hlsg)
3. [User Manual](https://www.elecrow.com/download/product/CIL12901M/ThinkNode-M1_User_Manual.pdf)
4. [Datasheet](https://www.elecrow.com/download/product/CIL12901M/ThinkNode%20M1_LoRa_Meshtastic_Transceiver_DataSheet.pdf)
5. [Elecrow&#174; ThinkNode M1 on GitHub](https://github.com/Elecrow-RD/ThinkNode-M1-LoRa-Meshtastic-Transceiver-With-1.54-EPD-Screen-GPS-function-nRF52840)
6. [Reddit thread](https://www.reddit.com/r/meshtastic/comments/1kgo1n4/elecrow_thinknode_m1_arrived_some_impressions/)
7. [Unboxing Elecrow ThinkNode M1 & M2 video](https://www.youtube.com/watch?v=dA7PuCYg9oc)

<br>

## Troubleshooting

If USB bootloader located in nRF52840 MCU's internal flash memory gets corrupt - the device appears as a 'bricked' one.

Elecrow gives an access to Serial Wire Debug (SWD) 2.54 mm spaced pads on the PCB.

<br>

<img src="https://github.com/user-attachments/assets/8f61787c-940f-4ba0-93f8-7cfbf25609dd" width="400">

<br>
<br>

If necessary, one can repair the bootloader by means of the [ST-LINK V2 adapter](https://github.com/lyusupov/SoftRF/wiki/Handheld-Edition#optional).

A properly set nRF52840 internal flash memory layout should look like this:

<img src="https://github.com/user-attachments/assets/5d7b442d-dfee-4a1b-b2b7-b2afcf88df80" />
