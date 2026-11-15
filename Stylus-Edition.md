
<!--<img width="600" src="https://lilygo.cc/cdn/shop/files/LILYGO-T-Impulse-Plus_5.jpg" />-->
<img width="800" height="476" alt="Stylus-1" src="https://github.com/user-attachments/assets/0c45a01b-6d6c-4d93-b3eb-597b2d7d373f" />

<br>
<br>

* [Compatibility](https://github.com/lyusupov/SoftRF/wiki/Stylus-Edition#compatibility-1)
* [Stylus vs Bracelet](https://github.com/lyusupov/SoftRF/wiki/Stylus-Edition#stylus-vs-bracelet)
* [Stylus vs Card Mark II](https://github.com/lyusupov/SoftRF/wiki/Stylus-Edition#stylus-vs-card-mark-ii)
* [Disclaimer](https://github.com/lyusupov/SoftRF/wiki/Stylus-Edition#disclaimer)
* [Bill of materials](https://github.com/lyusupov/SoftRF/wiki/Stylus-Edition#bill-of-materials)
* [Quick start](https://github.com/lyusupov/SoftRF/wiki/Stylus-Edition#quick-start)
* [Settings](https://github.com/lyusupov/SoftRF/wiki/Stylus-Edition#settings)
* [Buttons](https://github.com/lyusupov/SoftRF/wiki/Stylus-Edition#buttons)
* [Screen pages](https://github.com/lyusupov/SoftRF/wiki/Stylus-Edition#screen-pages)
* [Bluetooth LE](https://github.com/lyusupov/SoftRF/wiki/Stylus-Edition#bluetooth-le)
* [Optional equipment](https://github.com/lyusupov/SoftRF/wiki/Stylus-Edition#optional-equipment)
    * [SkyView](https://github.com/lyusupov/SoftRF/wiki/Stylus-Edition#skyview)
* [Links](https://github.com/lyusupov/SoftRF/wiki/Stylus-Edition#additional-information-on-t-impulse-plus-product)

<br>

**Stylus Edition** is a successor of SoftRF [**Bracelet Edition**](https://github.com/lyusupov/SoftRF/wiki/Bracelet-Edition).

It is supposed to require minimal skills from a builder to begin with and gives an opportunity to evaluate if the SoftRF technology is appropriate for your needs.<br>

**Stylus Edition** is based on a partner's hardware - [**LilyGO&#174; T-Impulse Plus**](https://github.com/lyusupov/SoftRF/wiki/Stylus-Edition#bill-of-materials) product, which is available for direct purchase from manufacturer at more or less reasonable price ( 40+ USD ).

<img width="600" src="https://cdn.shopify.com/s/files/1/0617/7190/7253/files/LILYGO-T-Impulse-Plus_2.jpg" />

The **T-Impulse Plus** is an example of cutting edge technology. It contains
* Nordic nRF52840 Low Power MCU
* Semtech SX1262 Long Range Low Power RF Transceiver **with TCXO** clock source
* u-blox MIA-M10Q GNSS Receiver
* 0.49" I<sup>2</sup>C OLED display
* Zetta ZD25WQ32B 4 Mbytes QSPI flash memory storage
* TDK InvenSense ICM-20948 Inertial Measurement Unit

<img width="600" src="https://cdn.shopify.com/s/files/1/0617/7190/7253/files/LILYGO-T-Impulse-Plus_1.jpg" />

<br>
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

## Stylus vs Bracelet


Edition|[Bracelet](https://github.com/lyusupov/SoftRF/wiki/Bracelet-Edition)|Stylus&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg)
---|---|---
First appearance|2021|2026
Manufacturer|LilyGO|LilyGO
SoC|STMicroelectronics<br>STM32L073Z|Nordic&nbsp;Semi<br>nRF52840
sub-1GHz radio|Semtech SX1276|Semtech SX1262
sub-1GHz antenna|internal, PCB|external, spring
Bluetooth||5 LE
Display|0.49" OLED 64x32|0.49" OLED 64x32
Battery|Li-Ion 250 mAh|Li-Ion 200 mAh
GNSS receiver|Sony CXD5603GF|u-blox MIA-M10Q&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg)
USB|2.0 device|2.0 device
Sensors|TDK InvenSense ICM-20948 IMU|TDK InvenSense ICM-20948 IMU
QSPI flash memory|&nbsp;|4 MB
Haptic||vibration&nbsp;motor

### Summary

New **Stylus Edition** ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg)
* has **more effective** sub-1GHz **antenna** type
* uses **Bluetooth LE** for wireless communication with smartphone / tablet
* **10**-th generation&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg) of **u-blox GNSS** chip
* built-in **vibration** motor and **4 Mbytes** of flash memory storage

<br>

## Stylus vs Card Mark II

This is a picture of SoftRF [**Card Mk.II**](https://github.com/lyusupov/SoftRF/wiki/Card-Edition-MkII) and **Stylus** Editions, side by side.

<br>

<img width="600" alt="Stylus-2" src="https://github.com/user-attachments/assets/67e42e02-4bb8-47c7-9d98-7252998ce17f" />

<br>
<br>

## Disclaimer

SoftRF firmware for Stylus Edition is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  

Author of SoftRF firmware:
- will reject any hardware related claims associated with LilyGO&#174; T-Impulse Plus product. Ask for support from seller or manufacturer ;
- reserves the right to suspend or terminate support of LilyGO&#174; T-Impulse Plus in the firmware at any time.

For the time being ( Jul '26 ) there were **no** critical hardware issues reported for current version of the T-Impulse Plus product. However things my change over the time...<br>
If you have issues with bringing up your new LilyGO&#174; T-Impulse Plus or just not happy with the device - be prepared to execute your Purchase Protection plan.

<br>

## Bill of materials

### Required

Number|Part|Qty|Picture|Source
---|---|---|---|--- 
1|LilyGO&#174;<br>T-Impulse Plus&nbsp;<sup>3</sup>|1|![](https://cdn.shopify.com/s/files/1/0617/7190/7253/files/LILYGO-T-Impulse-Plus_3.jpg)|[LilyGO&nbsp;Store](https://lilygo.cc/products/t-lmpulse-plus)


<sup>3</sup> - **868 MHz** variant is applicable for these world regions: **EU**, **RU**, **NZ**, **SA**, **IN** ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **915 MHz** - **US**, **CA**, **AU**, **IL**, **KR** ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **433 MHz** - **CN** .<br>
<br>

## Quick start

> [!IMPORTANT]  
> **Stylus Edition** is currently supported by recent [**Maintenance Update 1.9.2**](https://github.com/lyusupov/SoftRF/releases/tag/1.9.2) ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg)  only.

<!--
> [!IMPORTANT]  
> For the time being, users of **Stylus Edition** should [**build the SoftRF firmware binary**](https://github.com/lyusupov/SoftRF/tree/master/software/firmware/source#nrf52840) by themselves.

> [!TIP]  
> One can try a **Beta** version of the Stylus firmware binary [**from this location**](https://github.com/user-attachments/files/30489464/SoftRF_TImpulse_Plus_6.zip).
-->

1. follow [these instructions](https://github.com/lyusupov/SoftRF/tree/master/software/firmware/binaries#nrf52840) to install the firmware ;
2. use [instructions for Card Edition](https://github.com/lyusupov/SoftRF/wiki/Card-Edition.-Quick-start) to start operating with your delivered **Stylus** device.<br> Begin with **Step 9**.

<br>

## Settings

[<img src="https://github.com/lyusupov/SoftRF/blob/master/documents/images/SoftRF_Tool-7.jpg" width="600">](https://github.com/lyusupov/SoftRF/wiki/SoftRF-Configuration-Tool)

<img width="536" src="https://github.com/user-attachments/assets/042769ba-0bf0-40f7-80e2-55941668c9b3" />

<br>
<br>

Procedure of settings change is explained [on this page](https://github.com/lyusupov/SoftRF/wiki/Badge-settings).

Basic (radio) settings description is located [here](https://github.com/lyusupov/SoftRF/wiki/Settings).<br>

> [!IMPORTANT]  
> EASA **ADS-L** radio protocols selection is not applicable with current version of **SoftRF Tool** app for Android - use
> * [**SoftRF Configurator**](https://github.com/egzumer/softrf_configurator) app or
> * [**Online Tool**](http://soaringweather.no-ip.info/SoftRF/basic.html) method instead.

> [!TIP]
> One more third-party [**Online Tool**](https://gh4chris.github.io/SoftRF-online-configurator/) ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg) has been contributed recently.

### Default settings

Protocol|Aircraft type
---|---
FANET|Paraglider

If you are an application developer and you think about to add the **Stylus** configuration menu into your software, please, use:
* [C/C++ header file](https://github.com/lyusupov/SoftRF/blob/master/software/app/interface/SoftRF.h) 

<br>

## Buttons

### Touch button function

Watch this LilyGO&#174; **T-Impulse Plus** [Video on YouTube](https://www.youtube.com/watch?v=1MDTfxwB4cw) to see location of the touch sensor.

<br>

When unit is **Off**:<br>
- touch and release Touch button to turn the unit **On**.

When unit is **On**:<br>
- touch and release Touch button to cycle between [screen pages](https://github.com/lyusupov/SoftRF/wiki/Stylus-Edition#screen-pages) available, or
- touch and keep holding Touch button for 2-3 seconds to turn the unit **Off**.

<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/Bracelet-3.jpg" width="600">

### Reset button function

- press and release Reset button one time to restart the SoftRF unit, or
- press and release Reset button 2 times to proceed into [firmware download mode](https://github.com/lyusupov/SoftRF/tree/master/software/firmware/binaries#nrf52840).

<!--### Boot button function

- press and keep holding Reset button, then
- press and keep holding Boot button, then
- release Reset button, then
- release Boot button, to enter the device into (firmware) service mode.-->

<br>

## Screen pages

<img src="https://user-images.githubusercontent.com/5849637/121484632-135e5400-c9d8-11eb-80e7-fb70bc3a43e6.jpg" width="600">

<br>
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
* UART
* Battery
* Bluefruit device information
* OTA firmware update

<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/Badge-26.jpg" height="515" width="300">

<br>
<br>

This is a list of mobile applications that are known good to operate with the **Stylus Edition** over Bluetooth LE:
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

Please, use the [**Bluetooth LE** page](https://github.com/lyusupov/SoftRF/wiki/Badge-Edition.-Bluetooth-LE) for **Badge Edition** to get more information.

<br>

## Optional equipment

### SkyView

[**SkyView EZ**](https://github.com/lyusupov/SoftRF/wiki/SkyView-EZ) ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg) is a DIY companion device for **SoftRF Stylus Edition**.<br>
Recommended connection method is Bluetooth LE.

<br>

<p>&nbsp;&nbsp;&nbsp;<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/skyview-29-holder.jpg" height="296" width="243"></p>

<br>

[**SkyView Pico**](https://github.com/lyusupov/SoftRF/wiki/SkyView-Pico)

<p>&nbsp;&nbsp;&nbsp;<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/skyview-46.jpg" height="347" width="243"></p>

<br>

## Additional information on T-Impulse Plus product

1. [LilyGO&#174; product info](https://lilygo.cc/products/t-lmpulse-plus)
2. [LilyGO&#174; **T-Impulse Plus** Wiki](https://wiki.lilygo.cc/products/t-impulse-series/t-impulse-plus/)
3. LilyGO&#174; **T-Impulse Plus** [Video on YouTube](https://www.youtube.com/watch?v=1MDTfxwB4cw)
4. LilyGO&#174; **T-Impulse Plus** [product support pages on GitHub](https://github.com/Xinyuan-LilyGO/T-Impulse-Plus)
5. [Schematics](https://github.com/Xinyuan-LilyGO/T-Impulse-Plus/blob/main/project/T-Impulse-Plus_V1.0.pdf) ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg)


