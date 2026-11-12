![](https://media-cdn.elecrow.com/media/webp_image/catalog/product/cache/b6b9577937e6a96f50e53ddc42983628/t/h/thinknode_m6_1_1.webp)

* [Compatibility](https://github.com/lyusupov/SoftRF/wiki/Solaris-Edition#compatibility-3)
* [Certificates](https://github.com/lyusupov/SoftRF/wiki/Solaris-Edition#certificates)
* [Disclaimer](https://github.com/lyusupov/SoftRF/wiki/Solaris-Edition#disclaimer)
* [Bill of materials](https://github.com/lyusupov/SoftRF/wiki/Solaris-Edition#bill-of-materials)
    * [Required](https://github.com/lyusupov/SoftRF/wiki/Solaris-Edition#required)
    * [Recommended](https://github.com/lyusupov/SoftRF/wiki/Solaris-Edition#recommended)
    * [Optional](https://github.com/lyusupov/SoftRF/wiki/Solaris-Edition#optional)
* [Quick start](https://github.com/lyusupov/SoftRF/wiki/Solaris-Edition#quick-start)
* [Settings](https://github.com/lyusupov/SoftRF/wiki/Solaris-Edition#settings)
* [LEDs](https://github.com/lyusupov/SoftRF/wiki/Solaris-Edition#leds)
* [Buttons](https://github.com/lyusupov/SoftRF/wiki/Solaris-Edition#buttons)
* [Bluetooth LE](https://github.com/lyusupov/SoftRF/wiki/Solaris-Edition#bluetooth-le)
* [Device Id](https://github.com/lyusupov/SoftRF/wiki/Solaris-Edition#device-id)
* [Battery life](https://github.com/lyusupov/SoftRF/wiki/Solaris-Edition#battery-life)
    * [Charging](https://github.com/lyusupov/SoftRF/wiki/Solaris-Edition#charging)
* [Optional equipment](https://github.com/lyusupov/SoftRF/wiki/Solaris-Edition#optional-equipment)
    * [SkyView](https://github.com/lyusupov/SoftRF/wiki/Solaris-Edition#skyview)
* [Links](https://github.com/lyusupov/SoftRF/wiki/Solaris-Edition#additional-information-on-thinknode-m6)
* [Troubleshooting](https://github.com/lyusupov/SoftRF/wiki/Solaris-Edition#troubleshooting)

<br>

**Solaris Edition** is a variant of [SoftRF](https://github.com/lyusupov/SoftRF) DIY GA proximity awareness device been implemented in an **IP65 weatherproof**, **solar panel** form factor.

**Solaris** employs a concept of "**once installed on an aircraft - it runs forever**". Air traffic data gets delivered to a user by means of a [**wireless Bluetooth LE connection**](https://github.com/lyusupov/SoftRF/wiki/Solaris-Edition#bluetooth-le). Device settings are accessible by the Bluetooth LE as well. A data transfer over [**wired connection is also available**](https://github.com/lyusupov/SoftRF/wiki/Solaris-Edition#serial-port) as an alternative method.

There is an option to [**connect an external air pressure sensor**](https://github.com/lyusupov/SoftRF/wiki/Solaris-Edition#sensor-wiring) by means of I<sup>2</sup>C bus.

This device is supposed to require minimal skills from a user to begin with and gives an opportunity to evaluate if the SoftRF technology is appropriate for your needs.

**Solaris** is based on third-party's hardware - [**Elecrow&#174; ThinkNode M6**](https://github.com/lyusupov/SoftRF/wiki/Solaris-Edition#required) product, which is available for direct purchase from manufacturer at more or less reasonable price (80+ USD).<br>

![](https://media-cdn.elecrow.com/media/webp_image/wysiwyg/products/2025/LMM14606D/interface_overview_of_thinknode_m6.webp)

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

**Elecrow&#174; ThinkNode M6** has the following certificates of compliance :

* (EU) CE : [VERIFICATION OF CONFORMITY](https://www.elecrow.com/download/product/LMM14106D/CE_and_FCC_Report.zip)
* (US) FCC ID : [**2BDNA-TNM6-ELE**](https://www.fccinsights.com/shenzhen-elecrow-limited/2BDNA-TNM6-ELE) , [EMC TEST REPORT](https://www.elecrow.com/download/product/LMM14106D/CE_and_FCC_Report.zip)

It means that this device is approved by corresponding agencies for:
- land use and
- with genuine factory firmware.

<br>

## Disclaimer

SoftRF firmware for Solaris Edition is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  

In general a lot of Chinese DIY electronics manufacturers are known to behave this way:
* sometimes they may not apply necessary **Q.C.** before releasing of a product from factory ;
* they may arbitrary change schematics and electronic components from one batch to the next one.

Author of SoftRF firmware:
* will reject any hardware related claims associated with Elecrow&#174; ThinkNode M6 product. Ask for support from seller or manufacturer ;
* reserves the right to suspend or terminate support of Elecrow&#174; ThinkNode M6 in the firmware at any time.

For the time being ( Sep'25 ) there were **no** critical hardware issues reported for current version of the ThinkNode M6 product. However things my change over the time...<br>
If you have issues with bringing up your new Elecrow&#174; ThinkNode M6 or just not happy with the product - be prepared to execute your Purchase Protection plan.

<br>

## Bill of materials

### Required

Number|Part|Qty|Picture|Source
---|---|---|---|--- 
1|Elecrow&#174;<br>ThinkNode M6&nbsp;<sup>2</sup>|1|![](https://www.elecrow.com/wiki/assets/images/ThinkNode_M6_Outdoor_Solar_Power_for_Meshtastic_Powered_By_nRF52840_Supports_GPS/thinknode_m6_1.webp)|[Elecrow&nbsp;Store<br>1](https://www.elecrow.com/thinknode-m6-outdoor-solar-power-for-meshtastic-powered-by-nrf52840-supports-gps.html)&nbsp;[2](https://www.elecrow.com/thinknode-m6-outdoor-solar-power-for-lora-powered-by-nrf52840-supports-gps.html)<br>[AliExpress<br>1](https://www.aliexpress.com/item/1005011623083917.html)&nbsp;[2](https://www.aliexpress.com/item/1005010555402043.html)&nbsp;[3](https://www.aliexpress.com/item/1005010555406030.html)

<sup>2</sup> - **868 MHz** variant is applicable for these world regions: **EU**, **RU**, **NZ**, **SA**, **IN** ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **915 MHz** - **US**, **CA**, **AU**, **KR**, **IL**.<br>

### Recommended

Number|Part|Qty|Picture|Source
---|---|---|---|--- 
2|SP11 male connector|2|![](https://github.com/user-attachments/assets/44f5767a-7881-4ada-a61c-8a6d1bf9612f)|TBD <!-- [AliExpress](https://www.aliexpress.com/item/1005009320193072.html?sku_id=12000048738757505) -->

### Optional

Number|Part|Qty|Picture|Source
---|---|---|---|--- 
3|Bosch BMP280 pressure sensor|1|![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/bom/bmp-280.jpg)|[AliExpress](http://s.click.aliexpress.com/e/Ole590MC)<br>

<br>

## Quick start

1. follow [these instructions](https://github.com/lyusupov/SoftRF/tree/master/software/firmware/binaries#nrf52840) to install the firmware ;
2. use [instructions for Card Edition](https://github.com/lyusupov/SoftRF/wiki/Card-Edition.-Quick-start) to start operating with your delivered **Solaris** device.<br> Begin with **Step 9**.

<br>

## Settings

[<img src="https://github.com/lyusupov/SoftRF/blob/master/documents/images/SoftRF_Tool-7.jpg" width="600">](https://github.com/lyusupov/SoftRF/wiki/SoftRF-Configuration-Tool)

<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/Solaris-1.jpg" width="600">

<br>
<br>

Procedure of settings change is explained [on this page](https://github.com/lyusupov/SoftRF/wiki/Badge-settings).

Basic (radio) settings description is located [here](https://github.com/lyusupov/SoftRF/wiki/Settings).<br>

> [!IMPORTANT]  
> EASA **ADS-L** radio protocols selection is not applicable with current version of **SoftRF Tool** app for Android - use
> * [**SoftRF Configurator**](https://github.com/egzumer/softrf_configurator) app or
> * [**Online Tool**](http://soaringweather.no-ip.info/SoftRF/basic.html) method instead.

If you are an application developer and you think about to add the **Solaris** configuration menu into your software, please, use:
* [C/C++ header file](https://github.com/lyusupov/SoftRF/blob/master/software/app/interface/SoftRF.h) 

<br>

## LEDs

Red LED indicates unit power on status.<br>
Flashing red LED indicates low battery charge level.

Blue LED has no function at this time.

## Buttons

When unit is **Off**:<br>
- press and release FUNCTION button to turn the unit **On**.

When unit is **On**:<br>

Button(s)|Operation
---|---
FUNCTION|press and keep holding FUNCTION button for 2-3 seconds to turn the unit **Off**
RESET (once)| reboot the device
RESET (twice)|enter into bootloader mode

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

This is a list of mobile applications that are known good to operate with the **Solaris Edition** over Bluetooth LE:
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
Active|<p align="center">70 mA</p>

Operating time from a full charge depends on your actual battery capacity.

When battery charge level is getting low - the red LED will start flashing to indicate that charging is necessary.<br>
When battery charge level is almost "zero" - the **Solaris** will enter into low power (`deep sleep`) mode.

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

<!-- ![](https://www.elecrow.com/wiki/assets/images/ThinkNode_M6_Outdoor_Solar_Power_for_Meshtastic_Powered_By_nRF52840_Supports_GPS/thinknode_M6-08.webp) -->

<img src="https://www.elecrow.com/wiki/assets/images/ThinkNode_M6_Outdoor_Solar_Power_for_LoRa_Powered_By_nRF52840_Supports/image35.webp" width="800">

### Sensor wiring

Elecrow&#174; ThinkNode M6|BMP280
---|--- 
3V3|<p align="center">VCC</p>
GND|<p align="center">GND</p>
P0.08|<p align="center">SCL</p> 
P1.09|<p align="center">SDA</p> 

> [!WARNING]  
> Reported pressure altitude value may deviate from true value at any time.

<br>

### Serial port

There is an option to connect an external RS-232C device to UART pins of the Elecrow&#174; ThinkNode M6 MCU.

Function|Elecrow&#174; TN-M6|RS-232 adapter
---|---|--
**Tx**D|<p align="center">P0.24</p>|<p align="center">**Rx**D</p>
**Rx**D|<p align="center">P0.22</p>|<p align="center">**Tx**D</p>
Power|<p align="center">3V3</p>|<p align="center">VCC</p>
Ground|<p align="center">GND</p>|<p align="center">GND</p>

**Signal levels**: 3.3 Volt<br>
**Connection settings**: 38400 bps, 8N1<br>

<br>

Use the [**SoftRF Configuration Tool**](https://github.com/lyusupov/SoftRF/wiki/SoftRF-Configuration-Tool) to alter direction of data output.

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Badge-51.jpg)

<br>

### SkyView

[**SkyView EZ**](https://github.com/lyusupov/SoftRF/wiki/SkyView-EZ) ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg) is a DIY companion device for **SoftRF Solaris Edition**.

<p>&nbsp;&nbsp;&nbsp;<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/skyview-29-holder.jpg" height="296" width="243"></p>

<br>

[**SkyView Pico**](https://github.com/lyusupov/SoftRF/wiki/SkyView-Pico)

<p>&nbsp;&nbsp;&nbsp;<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/skyview-46.jpg" height="347" width="243"></p>

<br>

## Additional information on ThinkNode M6

1. [Elecrow&#174; ThinkNode M6 Wiki](https://www.elecrow.com/wiki/ThinkNode_M6_Outdoor_Solar_Power_for_LoRa_Powered_By_nRF52840_Supports_GPS-868_MHz.html) <!--(https://www.elecrow.com/wiki/ThinkNode_M6_Outdoor_Solar_Power_for_Meshtastic_Powered_By_nRF52840_Supports_GPS.html)-->
2. [User Manual](https://www.elecrow.com/download/product/LMM14106D/ThinkNode_M6_Outdoor_Solar_Power_for_Meshtastic_User_Manual.pdf)
3. [Elecrow&#174; ThinkNode M6 on GitHub](https://github.com/Elecrow-RD/ThinkNode-M6-Outdoor-Solar-Power-for-LoRa)
4. [A review of Elecrow&#174; ThinkNode M6 on CNX Software](https://www.cnx-software.com/2026/03/17/review-thinknode-m6-outdoor-solar-power-for-meshtastic/)

<br>

## Troubleshooting

1. If you are in doubts that your device powers up properly - you can monitor the boot sequence with [USB cable connection](https://googlechromelabs.github.io/serial-terminal/) ( **38400, 8N1** ).<br>
   This is how a good boot log looks like:

<img width="800" src="https://github.com/user-attachments/assets/73b19d51-af9f-4add-9463-47c1ef180031" />
