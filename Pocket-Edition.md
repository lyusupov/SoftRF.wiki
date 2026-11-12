<!--<img src="https://media-cdn.elecrow.com/media/webp_image/catalog/product/cache/b6b9577937e6a96f50e53ddc42983628/t/h/thinknode_m3_lorwan_tracker_with_lanyard_1.webp" width="800">-->
![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Pocket-3.jpg)

<br>
<br>

* [Compatibility](https://github.com/lyusupov/SoftRF/wiki/Pocket-Edition#compatibility-3)
* [Certificates](https://github.com/lyusupov/SoftRF/wiki/Pocket-Edition#certificates)
* [Pocket vs Card](https://github.com/lyusupov/SoftRF/wiki/Pocket-Edition#pocket-vs-card)
* [Disclaimer](https://github.com/lyusupov/SoftRF/wiki/Pocket-Edition#disclaimer)
* [Bill of materials](https://github.com/lyusupov/SoftRF/wiki/Pocket-Edition#bill-of-materials)
* [Quick start](https://github.com/lyusupov/SoftRF/wiki/Pocket-Edition#quick-start)
* [Settings](https://github.com/lyusupov/SoftRF/wiki/Pocket-Edition#settings)
* [LEDs](https://github.com/lyusupov/SoftRF/wiki/Pocket-Edition#leds)
* [Buzzer](https://github.com/lyusupov/SoftRF/wiki/Pocket-Edition#buzzer)
* [Button](https://github.com/lyusupov/SoftRF/wiki/Pocket-Edition#button)
* [Bluetooth LE](https://github.com/lyusupov/SoftRF/wiki/Pocket-Edition#bluetooth-le)
* [Device Id](https://github.com/lyusupov/SoftRF/wiki/Pocket-Edition#device-id)
* [Battery life](https://github.com/lyusupov/SoftRF/wiki/Pocket-Edition#battery-life)
    * [Charging](https://github.com/lyusupov/SoftRF/wiki/Pocket-Edition#charging)
* [Optional equipment](https://github.com/lyusupov/SoftRF/wiki/Pocket-Edition#optional-equipment)
    * [SkyView](https://github.com/lyusupov/SoftRF/wiki/Pocket-Edition#skyview)
* [Links](https://github.com/lyusupov/SoftRF/wiki/Pocket-Edition#additional-information-on-thinknode-m3)
* [Troubleshooting](https://github.com/lyusupov/SoftRF/wiki/Pocket-Edition#troubleshooting)

<br>

**Pocket Edition** is a variant of [**SoftRF**](https://github.com/lyusupov/SoftRF) DIY GA proximity awareness device been implemented in a small, lightweight form factor.

The device is supposed to require minimal skills from a user to begin with and gives an opportunity to evaluate if the SoftRF technology is appropriate for your needs.

**Pocket** is based on third-party's hardware - [**Elecrow&#174; ThinkNode M3**](https://github.com/lyusupov/SoftRF/wiki/Pocket-Edition#bill-of-materials) product, which is available for direct purchase from manufacturer at more or less reasonable price (30+ USD).<br>


<img src="https://media-cdn.elecrow.com/media/webp_image/catalog/product/cache/b6b9577937e6a96f50e53ddc42983628/h/a/hardware_overview_of_thinknode_m3_lorwan_tracker.webp" width="800">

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

## Certificates

**Elecrow&#174; ThinkNode M3** has the following certificates of compliance :

* (EU) CE &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; : [**CE RED**](https://www.elecrow.com/download/product/ILO13903D/ThinkNode-M3%C2%A0CE-RED_Cert.pdf)
* (US) FCC ID : [**2BDNA-TNM3-ELE**](https://www.elecrow.com/download/product/ILO13903D/ThinkNode_M3_FCC.pdf)

It means that this device is approved by corresponding agencies for:
- land use and
- with genuine factory firmware.

<br>

## Pocket vs Card

This is a picture of SoftRF [**Card**](https://github.com/lyusupov/SoftRF/wiki/Card-Edition) and **Pocket** Editions, side by side.

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Pocket-2.jpg)

<br>

Edition|[Card](https://github.com/lyusupov/SoftRF/wiki/Card-Edition)&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg)|Pocket&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg)
---|---|---
First appearance|2024|2025
Manufacturer|Seeed Studio|Elecrow
SoC|Nordic nRF52840|Nordic nRF52840
sub-1GHz radio|Semtech LR1110&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg)|Semtech LR1110&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg)
sub-1GHz antenna|internal, PCB|internal, PCB
Battery|Li-Ion 700 mAh|Li-Ion 760 mAh
GNSS receiver|Airoha AG3335|HZM AT6558
USB|2.0 device|2.0 device
LED(s)|green|green<br>red<br>blue
Button(s)|1 pc.|1 pc.
Buzzer(s)|1 pc.|1 pc.
Sensors|QMA6100P accelerometer<br>light<br>temperature|SC7A20H accelerometer<br>AHT20 humidity &<br>temperature
Water and dust<br>resistance|[IP65](https://en.wikipedia.org/wiki/IP_code)|[IP66](https://en.wikipedia.org/wiki/IP_code)
Certificates|[FCC, CE](https://github.com/lyusupov/SoftRF/wiki/Card-Edition#certificates)|[FCC, CE](https://github.com/lyusupov/SoftRF/wiki/Pocket-Edition#certificates)
Weight (g)|32|38.5
Thickness (mm)|6.5|10
Accessories|USB cable|USB cable<br>fixed base<br>lanyard

### Summary

* M3 has more of LEDs
* buzzer sounds a little bit louder than **Card** Edition does
* the device is accompanied with a nice "fixed base" clip
* Elecrow ThinkNode M3 comes with pre-installed Adafruit bootloader and the most widely used Nordic SoftDevice version 6.1.1. It makes [**a lot easier to install SoftRF firmware on the M3**](https://github.com/lyusupov/SoftRF/tree/master/software/firmware/binaries#nrf52840) rather than Seeed T1000-E - no extra steps necessary, just drag and drop a UF2 file and that's it. 

<br>

## Disclaimer

SoftRF firmware for Pocket Edition is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  

In general a lot of Chinese DIY electronics manufacturers are known to behave this way:
* sometimes they may not apply necessary **Q.C.** before releasing of a product from factory ;
* they may arbitrary change schematics and electronic components from one batch to the next one.

Author of SoftRF firmware:
* will reject any hardware related claims associated with Elecrow&#174; ThinkNode M3 product. Ask for support from seller or manufacturer ;
* reserves the right to suspend or terminate support of Elecrow&#174; ThinkNode M3 in the firmware at any time.

For the time being ( Oct'25 ) there were **no** critical hardware issues reported for current version of the ThinkNode M3 product. However things my change over the time...<br>
If you have issues with bringing up your new Elecrow&#174; ThinkNode M3 or just not happy with the product - be prepared to execute your Purchase Protection plan.

<br>

## Bill of materials

Number|Part|Qty|Picture|Source
---|---|---|---|--- 
1|Elecrow&#174;<br>ThinkNode M3&nbsp;<sup>2</sup>|1|![](https://media-cdn.elecrow.com/media/webp_image/catalog/product/cache/b6b9577937e6a96f50e53ddc42983628/p/a/package_list_of_thinknode_m3_tracker_1.webp)|[Elecrow&nbsp;Store<br>1](https://www.elecrow.com/thinknode-m3-lorawan-tracker-with-gps-wifi-ble-function-for-indoor-and-outdoor-positioning.html)&nbsp;[2](https://www.elecrow.com/thinknode-m3-meshtastic-tracker-with-gps-wifi-ble-function-for-indoor-and-outdoor-positioning.html)<br>[AliExpress<br>1](https://www.aliexpress.com/item/1005011623966939.html)

<sup>2</sup> - **868 MHz** variant is applicable for these world regions: **EU**, **RU**, **NZ**, **SA**, **IN** ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **915 MHz** - **US**, **CA**, **AU**, **KR**, **IL**.<br>

<br>

## Quick start

1. follow [these instructions](https://github.com/lyusupov/SoftRF/tree/master/software/firmware/binaries#nrf52840) to install the firmware ;
2. use [instructions for Card Edition](https://github.com/lyusupov/SoftRF/wiki/Card-Edition.-Quick-start) to start operating with your delivered **Pocket** device.<br> Begin with **Step 9**.

<br>

## Settings

[<img src="https://github.com/lyusupov/SoftRF/blob/master/documents/images/SoftRF_Tool-7.jpg" width="600">](https://github.com/lyusupov/SoftRF/wiki/SoftRF-Configuration-Tool)

<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/Pocket-1.jpg" width="600">

<br>
<br>

Procedure of settings change is explained [on this page](https://github.com/lyusupov/SoftRF/wiki/Badge-settings).

Basic (radio) settings description is located [here](https://github.com/lyusupov/SoftRF/wiki/Settings).<br>

> [!IMPORTANT]  
> EASA **ADS-L** radio protocols selection is not applicable with current version of **SoftRF Tool** app for Android - use
> * [**SoftRF Configurator**](https://github.com/egzumer/softrf_configurator) app or
> * [**Online Tool**](http://soaringweather.no-ip.info/SoftRF/basic.html) method instead.

### Default settings

Protocol|Aircraft type
---|---
FANET|Paraglider

If you are an application developer and you think about to add the **Pocket** configuration menu into your software, please, use:
* [C/C++ header file](https://github.com/lyusupov/SoftRF/blob/master/software/app/interface/SoftRF.h) 

<br>

## LEDs

Green LED indicates unit power on status.<br>
Flashing green LED indicates low battery charge level.

## Buzzer

The buzzer makes a four-tone sound at boot time to indicate completion of initialization sequence.

It plays a short melody at very first GNSS fix. A positive GNSS fix is required to start transmitting of radio packets and to decode received ones properly.

When air traffic situation needs attention from a pilot - the **Pocket** makes one tone beep.

## Button

When unit is **Off**:<br>
- press and release the button to turn the unit **On**.

When unit is **On**:<br>
- press, keep holding for 2 seconds then release the button to turn the unit **Off**.

> [!IMPORTANT]
> The **Off** button function has no effect until completion of boot sequence indicated by the buzzer sound.

<br>
<br>

Press and keep holding the button for more than 20 seconds to enter [**Adafruit bootloader USB Mass Storage mode**](https://github.com/lyusupov/SoftRF/blob/master/software/firmware/binaries/README.md#nrf52840).

When unit is in **Adafruit bootloader USB Mass Storage mode**:<br>
- press, keep holding for more than 10 seconds then release the button to leave the **Adafruit bootloader USB Mass Storage mode**.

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

This is a list of mobile applications that are known good to operate with the **Pocket Edition** over Bluetooth LE:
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

## Device Id

When a user wants to register a SoftRF device in OGN or other aircrafts database - it's Id can be obtained with assistance of **SoftRF Tool** application.

Protocol|Id
---|---
OGNTP<br>Legacy<br>P3I<br>ADS-L<br>PRoL|![](https://github.com/user-attachments/assets/4e81e60c-1ebc-4737-a7a8-c7030908b6f4)
FANET|![](https://github.com/user-attachments/assets/b664d0f3-2e45-4f76-a66b-86de369a54c9)

<br>

## Battery life

Current consumption from 3.7 Volt battery:

Mode|Average current
---|--- 
Active|<p align="center">TBD</p>
Sleep&nbsp;<sup>3</sup>|<p align="center">0.6 mA</p>

<sup>3</sup> - the value may vary for different hardware revisions and firmware versions

Operating time from a full charge depends on your actual battery capacity.

When battery charge level is getting low - the green LED will start flashing to indicate that charging is necessary.<br>
When battery charge level is almost "zero" - the **Pocket** will enter into low power (`deep sleep`) mode.

### Charging

* device is **ON**

Use a Bluetooth LE app, such as [**SoftRF Configurator**](https://github.com/egzumer/softrf_configurator), to monitor charging progress / battery voltage.

<br>

<img src="https://github.com/user-attachments/assets/6d9913b4-e072-400e-bf8c-b3a2e3b87f8e" width="400">

<br>
<br>

* device is in **Sleep**

A tool like that can help to realize when charging process is complete.

<!--<img src="https://pcus.ru/image/cache/catalog/products/debug/usb-device/usb-doctor22-1000x1340.JPG" width="250">-->
<img width="300" src="https://github.com/user-attachments/assets/ff82eafb-4fef-437c-86cf-3c7793be86f2" />
<br>

<br>

## Optional equipment

### SkyView

[**SkyView EZ**](https://github.com/lyusupov/SoftRF/wiki/SkyView-EZ) ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg) is a DIY companion device for **SoftRF Pocket Edition**.

<p>&nbsp;&nbsp;&nbsp;<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/skyview-29-holder.jpg" height="296" width="243"></p>

<br>

[**SkyView Pico**](https://github.com/lyusupov/SoftRF/wiki/SkyView-Pico)

<p>&nbsp;&nbsp;&nbsp;<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/skyview-46.jpg" height="347" width="243"></p>

<br>

## Additional information on ThinkNode M3

1. [Elecrow&#174; ThinkNode M3 Wiki](https://www.elecrow.com/wiki/ThinkNode_M3_LoRaWan_Tracker_With_GPSWiFiBLE_function_For_Indoor_and_Outdoor_Positioning.html)
2. [User Manual](https://www.elecrow.com/download/product/ILM13803D/ThinkNode_M3_User_Manual.pdf)

<br>

## Troubleshooting

<!--
1. USB cable magnet does not stick to the device

If you were unfortunate to receive the ThinkNode M3 with **USB magnetic lock issue** - you can watch this video on how to apply a fix by reverting polarity of one of the cable's magnets:  https://www.youtube.com/watch?v=Pyd5iXhsMMQ

> [!CAUTION]
> Downside of this workaround is that **the USB cable becomes permissible to a reverse polarity connection**.<br>
> When you are going to connect this device to a PC - make sure that the USB magnetic lock is attached as shown on the picture:

<img src="https://github.com/user-attachments/assets/36d2e8b5-ec0f-4453-b836-f6d3106f60bf" width="400">
-->

1. If you are in doubts that your device powers up properly - you can monitor the boot sequence with [USB cable connection](https://googlechromelabs.github.io/serial-terminal/) ( **38400, 8N1** ).<br>
   This is how a good boot log looks like:

<img width="800" src="https://github.com/user-attachments/assets/8dcfb408-6685-4e6b-8f49-fddc2e5ab381" />

