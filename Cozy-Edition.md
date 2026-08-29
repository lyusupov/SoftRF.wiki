![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Cozy-1.jpg)

* [Compatibility](https://github.com/lyusupov/SoftRF/wiki/Cozy-Edition#compatibility-1)
* [Cozy vs Midi](https://github.com/lyusupov/SoftRF/wiki/Cozy-Edition#cozy-vs-midi)
* [Use cases](https://github.com/lyusupov/SoftRF/wiki/Cozy-Edition#use-cases)
* [Disclaimer](https://github.com/lyusupov/SoftRF/wiki/Cozy-Edition#disclaimer)
* [Bill of materials](https://github.com/lyusupov/SoftRF/wiki/Cozy-Edition#bill-of-materials)
    * [Required](https://github.com/lyusupov/SoftRF/wiki/Cozy-Edition#required)
    * [Recommended](https://github.com/lyusupov/SoftRF/wiki/Cozy-Edition#recommended)
    * [Optional](https://github.com/lyusupov/SoftRF/wiki/Cozy-Edition#optional)
* [Quick start](https://github.com/lyusupov/SoftRF/wiki/Cozy-Edition#quick-start)
* [Settings](https://github.com/lyusupov/SoftRF/wiki/Cozy-Edition#settings)
* [Buttons](https://github.com/lyusupov/SoftRF/wiki/Cozy-Edition#buttons)
* [Bluetooth LE](https://github.com/lyusupov/SoftRF/wiki/Cozy-Edition#bluetooth-le)
* [Enclosure](https://github.com/lyusupov/SoftRF/wiki/Cozy-Edition#enclosure)
* [Battery life](https://github.com/lyusupov/SoftRF/wiki/Cozy-Edition#battery-life)
* [Optional equipment](https://github.com/lyusupov/SoftRF/wiki/Cozy-Edition#optional-equipment)
    * [SkyView](https://github.com/lyusupov/SoftRF/wiki/Cozy-Edition#skyview)
    * [WebTop](https://github.com/lyusupov/SoftRF/wiki/Cozy-Edition#webtop)
* [Useful links](https://github.com/lyusupov/SoftRF/wiki/Cozy-Edition#additional-information-on-t114-tracker-board) 

<br>

**Cozy Edition** is a successor of SoftRF [**Midi Edition**](https://github.com/lyusupov/SoftRF/wiki/Midi-Edition).

It is supposed to require minimal skills from a builder to begin with and gives an opportunity to evaluate if the SoftRF technology is appropriate for your needs.<br>
<br>
The **Cozy** is based upon third-party's hardware - [**Heltec Mesh Node T114**](https://github.com/lyusupov/SoftRF/wiki/Cozy-Edition#required) board, which is available for direct purchase from manufacturer at more or less reasonable price (30+ USD).<br>

<img src="https://docs.heltec.org/en/node/nrf/_images/017.png" width="800">


**Mesh Node T114** is:
* a multipurpose ,
* DIY-friendly ,
* low power ,
* lightweight

\- LoRaWAN GNSS assets tracker board.<br>
<br>
The **T114 Tracker** is an example of cutting edge technology. It contains:
* Nordic nRF52840 SoC ;
* Semtech SX1262 Long Range Low Power RF Transceiver ;
* (optional) Quectel L76K GNSS receiver;
* 1.14" 240x135 SPI TFT display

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

<sup>1</sup> - it is necessary for a reader to distinguish the difference between statement "**compatible**"
and statement "**fully compatible**".<br>
&nbsp;&nbsp;&nbsp;&nbsp; SoftRF implements only a reasonable minimum of the protocols specs.
No "bells and whistles" so far.

## Cozy vs Midi

This is a picture of [**Midi**](https://github.com/lyusupov/SoftRF/wiki/Midi-Edition) and **Cozy** Editions, side by side.

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Cozy-2.jpg)

<br>


Edition|[Midi](https://github.com/lyusupov/SoftRF/wiki/Midi-Edition)|Cozy&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg)
---|---|---
First appearance|2023|2024
SoC|Espressif ESP32-S3|Nordic nRF52840
Flash memory|8 MB|1 MB
SRAM|512 KB|256 KB
Wi-Fi|802.11 b/g/n|
Bluetooth|5 LE|5.3 LE
sub-1GHz radio|SX1262|SX1262
Battery|ext. Li-Ion|ext. Li-Ion
GNSS|built-in UC6580|ext. AT6558
Display|built-in 0.96" TFT|built-in 1.14" TFT
USB|2.0 FS<br>Device/Host|2.0 FS<br>Device
Air pressure sensor|external BMP280|external BMP280

## Use cases

Same that the SoftRF [**Midi Edition**](https://github.com/lyusupov/SoftRF/wiki/Midi-Edition#use-cases) has.

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Cozy-3.jpg)

<br>
<br>

## Disclaimer

SoftRF firmware for Cozy Edition is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  

In general a lot of Chinese DIY electronics manufacturers are known to behave this way:
- sometimes they may not apply necessary **Q.C.** before releasing of a product from factory ;
- they may arbitrary change schematics and electronic components from one batch to the next one ;
- they may terminate manufacturing of a board just few months after initial production.

Author of SoftRF firmware:
- will reject any hardware related claims associated with Heltec T114 Tracker development kit. Ask for support from seller or manufacturer ;
- reserves the right to suspend or terminate support of Heltec T114 Tracker in the firmware at any time.

For the time being ( November '24 ) there were **no** critical hardware issues reported for current version (V2) of the T114 tracker. However things my change over the time...<br>
If you have issues with bringing up your new Heltec T114 Tracker or just not happy with the board - be prepared to execute your Purchase Protection plan.

## Bill of materials

### Required

Number|Part|Qty|Picture|Source
---|---|---|---|--- 
1|Heltec<br>T114 Tracker&nbsp;V2&nbsp;<sup>2</sup>&nbsp;<sup>3</sup>|1|![](https://heltec.org/wp-content/uploads/2024/08/9-1.png)|[AliExpress 1](https://s.click.aliexpress.com/e/_DlhS1Fb)&nbsp;[2](https://www.aliexpress.com/item/1005007606217987.html)&nbsp;[3](https://s.click.aliexpress.com/e/_DCX886V)<br>[Heltec Store](https://heltec.org/project/mesh-node-t114/)
2|GNSS module for T114|1|![](https://heltec.org/wp-content/uploads/2024/08/nrf6.png)|same as above

<sup>2</sup> - **868 MHz** variant is applicable for these world regions: **EU**, **RU**, **NZ**, **SA**, **IN** ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **915 MHz** - **US**, **CA**, **AU**, **KR**, **IL** ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **433 MHz** - **CN** .<br>
<sup>3</sup> - **SoftRF** firmware is designed to work with versions **V1.0** and **V2.0** of the Heltec T114 Tracker. Other versions may or may not work.<br>
<br>

### Recommended

Number|Part|Qty|Picture|Source
---|---|---|---|---
3|Enclosure|1|![](https://heltec.org/wp-content/uploads/2024/08/nrf5.png)|[AliExpress 1](https://s.click.aliexpress.com/e/_DlhS1Fb)&nbsp;[2](https://www.aliexpress.com/item/1005007606217987.html)&nbsp;[3](https://s.click.aliexpress.com/e/_DCX886V)<br>[Heltec Store](https://heltec.org/project/mesh-node-t114/)
4|SMA female to uFL adapter|1|![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/bom/SMA-IPEX.jpg)|[AliExpress](https://s.click.aliexpress.com/e/_AZ3TLT)<br>
5|868 MHz SMA dipole antenna&nbsp;<sup>4</sup>|1|![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/bom/ant_868_1.jpg)|[AliExpress](https://www.aliexpress.com/item/32811191641.html)
6|Antenna <br>868 MHz <sup>4</sup>|1|![](https://github.com/lyusupov/SoftRF/blob/master/documents/images/bom/ant1.jpg)|[EBay](http://www.ebay.com/itm/868mhz-antenna-868-mhz-WHIP-ANTENNA-Ham-Radio-long-range-transceiver-RF-Solution-/262595176897)<br>[AliExpress 1](https://www.aliexpress.com/item/868MHz-whip-wireless-antenna-RF-Solution-antenna-SMA-Male-1pcs/32811207766.html)&nbsp;[2](https://www.aliexpress.com/item/Antenna-868-Mhz-3dbi-Rubber-antenna-with-SMA-Plug-straight-connector/1553321879.html)
7|602248 560mAh Li-Po battery with JST 1.25mm 2pin connector|1|![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/bom/JST125-602248.jpg)|[AliExpress](https://s.click.aliexpress.com/e/_AcmEAN)<br>
8|Bosch BMP280 pressure sensor|1|![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/bom/bmp-280.jpg)|[AliExpress](http://s.click.aliexpress.com/e/Ole590MC)<br>

<sup>4</sup> - **868 MHz** variant is applicable for these world regions: **EU**, **RU**, **NZ**, **SA**, **IN** ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **915 MHz** - **US**, **CA**, **AU**, **KR**, **IL** ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **433 MHz** - **CN** .<br>

<br>

### Optional

Number|Part|Qty|Picture|Source
---|---|---|---|---
9|MAX3232 RS232<br>TTL adapter|1|<img src="https://github.com/lyusupov/SoftRF/blob/master/documents/images/bom/max3232.jpg" height="260" width="300">|[AliExpress](https://www.aliexpress.com/item/-/32968604067.html)
10|Bluetooth<br>HC-05|1|<img src="https://github.com/lyusupov/SoftRF/blob/master/documents/images/bom/hc05.jpg" width="300">|[AliExpress](https://www.aliexpress.com/item/-/32995406065.html)

<br>

## Quick start

Use [these instructions](https://github.com/lyusupov/SoftRF/wiki/Cozy-Edition.-Quick-start) to start operating with your delivered **Cozy** device.<br>

## Settings

[<img src="https://github.com/lyusupov/SoftRF/blob/master/documents/images/SoftRF_Tool-7.jpg" width="600" height="444">](https://github.com/lyusupov/SoftRF/wiki/SoftRF-Configuration-Tool)

Procedure of settings change is explained [on this page](https://github.com/lyusupov/SoftRF/wiki/Badge-settings).

Basic (radio) settings description is located [here](https://github.com/lyusupov/SoftRF/wiki/Settings).<br>

> [!IMPORTANT]  
> EASA **ADS-L** radio protocol selection is not applicable with current version of **SoftRF Tool** app for Android - use [**Online Tool**](http://soaringweather.no-ip.info/SoftRF/basic.html) method instead.

If you are an application developer and you think about to add the **Cozy** configuration menu into your software, please, use:
* [C/C++ header file](https://github.com/lyusupov/SoftRF/blob/master/software/app/interface/SoftRF.h) 

<br>

## Buttons

When unit is **Off**:<br>
- press and release USER button to turn the unit **On**.

When unit is **On**:<br>

Button(s)|Function
---|---
USER|press and keep holding USER button for 2-3 seconds to turn the unit **Off**<br><br><img src="https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Cozy-4.jpg" width="300">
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

This is a list of mobile applications that are known good to operate with the **Cozy Edition** over Bluetooth LE:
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

## Enclosure

This Heltec T114 enclosure is available as an option while placing an order:

<img src="https://heltec.org/wp-content/uploads/2024/08/nrf5.png" width="600">


## Battery life

Current consumption from 3.7 Volt battery:

Mode|Average current (mA)
---|--- 
Active<br>backlight ON|<p align="center">65 mA</p>
Sleep&nbsp;<sup>5</sup>|<p align="center">0.1 mA</p> 

<sup>5</sup> - the value may vary depending on the firmware version

Operating time from a full charge depends on your actual battery capacity.

When battery charge level is getting low - the white LED will start flashing to indicate that charging is necessary.<br>
When battery charge level is almost "zero" - the system will indicate "**LOW BAT**" message on TFT display for a few seconds then the device will enter into low power (`deep sleep`) mode.
<!--<img src="https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/midi-8.jpg" width="400">-->

## Optional equipment

### Sensor wiring

T114 Tracker|BMP280
---|--- 
3V3|<p align="center">VCC</p>
GND|<p align="center">GND</p>
0.13|<p align="center">SCL</p> 
0.16|<p align="center">SDA</p> 

> [!WARNING]  
> Reported pressure altitude value may deviate from true value at any time.

<br>

### Serial port

There is an option to connect an external RS-232C device to UART pins of the Heltec T114 Tracker MCU.

Function|Pin
---|---
**Tx**D|0.10
**Rx**D|0.09

**Signal levels**: 3.3 Volt<br>
**Connection settings**: 38400 bps, 8N1<br>

<br>

### SkyView

[**SkyView EZ**](https://github.com/lyusupov/SoftRF/wiki/SkyView-EZ) ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg) is a DIY companion device for **SoftRF Cozy Edition**.

<p>&nbsp;&nbsp;&nbsp;<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/skyview-29-holder.jpg" height="296" width="243"></p>

<br>

[**SkyView Pico**](https://github.com/lyusupov/SoftRF/wiki/SkyView-Pico)

<p>&nbsp;&nbsp;&nbsp;<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/skyview-46.jpg" height="347" width="243"></p>

<br>

### WebTop

**SoftRF** [**WebTop USB**](https://github.com/lyusupov/SoftRF/wiki/WebTop-USB) (USB to Wi-Fi adapter)

<img src="https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/bom/t-dongle-2.jpg" width="500"><br>

<br>

## Additional information on T114 Tracker board

1. [Heltec product info](https://docs.heltec.org/en/node/nrf/mesh_node_t114/index.html)
2. Schematics: [V1.0](https://resource.heltec.cn/download/Mesh_Node_T114/schematic_diagram.pdf)&nbsp; , &nbsp;[V2.0](https://resource.heltec.cn/download/Mesh_Node_T114/MeshNode-T114_V2.0_SCH(2).pdf)&nbsp;&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg)

<br>
