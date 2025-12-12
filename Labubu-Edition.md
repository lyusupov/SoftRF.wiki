![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Labubu-1.jpg)

<br>

* [Compatibility](https://github.com/lyusupov/SoftRF/wiki/Labubu-Edition#compatibility-1)
* [Labubu vs Balkan](https://github.com/lyusupov/SoftRF/wiki/Labubu-Edition#labubu-vs-balkan)
* [Disclaimer](https://github.com/lyusupov/SoftRF/wiki/Labubu-Edition#disclaimer)
* [Bill of materials](https://github.com/lyusupov/SoftRF/wiki/Labubu-Edition#bill-of-materials)
    * [Required](https://github.com/lyusupov/SoftRF/wiki/Labubu-Edition#required)
    * [Recommended](https://github.com/lyusupov/SoftRF/wiki/Labubu-Edition#recommended)
    * [Optional](https://github.com/lyusupov/SoftRF/wiki/Labubu-Edition#optional)
* [Wiring](https://github.com/lyusupov/SoftRF/wiki/Labubu-Edition#wiring)
    * [GNSS](https://github.com/lyusupov/SoftRF/wiki/Labubu-Edition#gnss)
    * [Sensor](https://github.com/lyusupov/SoftRF/wiki/Labubu-Edition#sensor)
* [Quick start](https://github.com/lyusupov/SoftRF/wiki/Labubu-Edition#quick-start)
* [Settings](https://github.com/lyusupov/SoftRF/wiki/Labubu-Edition#settings)
* [OLED](https://github.com/lyusupov/SoftRF/wiki/Labubu-Edition#oled-display)
* [LEDs](https://github.com/lyusupov/SoftRF/wiki/Labubu-Edition#leds)
* [Battery life](https://github.com/lyusupov/SoftRF/wiki/Labubu-Edition#battery-life)
* [Enclosure](https://github.com/lyusupov/SoftRF/wiki/Labubu-Edition#enclosure)
* [Optional equipment](https://github.com/lyusupov/SoftRF/wiki/Labubu-Edition#optional-equipment)
* [Links](https://github.com/lyusupov/SoftRF/wiki/Labubu-Edition#additional-information)

**Labubu Edition** is a successor of SoftRF [**Balkan Edition**](https://github.com/lyusupov/SoftRF/wiki/Balkan-Edition).

It is supposed to require minimal skills from a builder to begin with and gives an opportunity to evaluate if the SoftRF technology is appropriate for your needs.<br>
<br>
The **Labubu** is based upon third-party's hardware - [**LilyGO&#174; T3-STM32**](https://github.com/lyusupov/SoftRF/wiki/Labubu-Edition#required) board, which is available for direct purchase from manufacturer at more or less reasonable price (15+ USD).

<img src="https://lilygo.cc/cdn/shop/files/LILYGO-T3-STM32_1.jpg" width="600">

<br>

The **LilyGO&#174; T3-STM32** is an example of cutting edge technology. It contains:
* STMicroelectronics STM32**WL55**CC Low Power System-on-Chip ;
    * 32-bit ARM Cortex-M4 core @ 48 MHz
    * 32-bit ARM Cortex-M0+ core @ 48 MHz
    * 256KB Flash **with ECC**
    * 64KB RAM
    * Semtech **SX1262** sub-1 GHz Long Range Low Power RF Transceiver
* 0.96 inch 128x64 SSD1315 SPI OLED display ;
* Type-C USB power and data port ;
* JST PH 2.0mm Li-Ion battery connector ;
* 4.4-6V solar battery connector ;
* micro-SD card interface

<br>

![](https://cdn.shopify.com/s/files/1/0617/7190/7253/files/lilygo-T3-STM32.png)

<br>

## Compatibility <sup>2</sup>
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

<sup>2</sup> - it is necessary for a reader to distinguish the difference between statement "**compatible**"
and statement "**fully compatible**".<br>
&nbsp;&nbsp;&nbsp;&nbsp; SoftRF implements only a reasonable minimum of the protocols specs.
No "bells and whistles" so far.

<br>

## Labubu vs Balkan

Edition|[Balkan](https://github.com/lyusupov/SoftRF/wiki/Balkan-Edition)|Labubu&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg)
---|---|---
First appearance|2022|2025
Manufacturer|Olimex|LilyGO&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg)
SoC|STM32WL**E5**CC|STM32WL**55**CC
sub-1GHz radio|Semtech SX1262|Semtech SX1262
sub-1GHz antenna|external, SMA|external, SMA
GNSS|ext. U-blox 7|ext. Quectel L80
Display|ext. 0.96" I<sup>2</sup>C OLED|**built-in** 0.96" **SPI** OLED&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg)
USB|STM32L052K8U3<br>USB to UART<br>USB to SWD|CH9102<br>USB to UART<br><br>
Card interface||SPI micro-SD&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg)
Battery|ext. Li 3V (AA size)|ext. Li-Ion 3.7V
Button(s)|2 pcs.|2 pcs.
Sensors|IIS2MDCTR magnetometer<br>light<br>AHT20 temperature and humidity|ext. I<sup>2</sup>C Bosch BMP280<br><br><br>
Certificates|[CE](https://github.com/lyusupov/SoftRF/wiki/Balkan-Edition#certificates)&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg)|
Price|25+ EUR|15+ USD

<br>

## Disclaimer

SoftRF firmware for Labubu Edition is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  

Author of SoftRF firmware:
- will reject any hardware related claims associated with LilyGO&#174; T3-STM32 board. Ask for support from seller or manufacturer ;
- reserves the right to suspend or terminate support of LilyGO&#174; T3-STM32 in the firmware at any time.

For the time being ( December '25 ) there were **no** critical hardware issues reported for current version of the LilyGO&#174; T3-STM32. However things my change over the time...<br>
If you have issues with bringing up your new LilyGO&#174; T3-STM32 or just not happy with the board - be prepared to execute your Purchase Protection plan.

## Bill of materials

### Required

Number|Part|Qty|Picture|Source
---|---|---|---|--- 
1|LilyGO&#174; T3-STM32&nbsp;<sup>3</sup>|1|![](https://cdn.shopify.com/s/files/1/0617/7190/7253/files/T3-STM32-LILYGO_5.jpg)|[LilyGO&nbsp;Store](https://lilygo.cc/products/t3-stm32)<br>[AliExpress](https://www.aliexpress.com/item/1005008708608846.html)
2|Quectel L80<br>GPS module|1|<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/Uni-gnss-7.jpg" height="264" width="380">|[AliExpress](https://www.aliexpress.com/item/1005009101759643.html)

<sup>3</sup> - **868 MHz** variant is applicable for these world regions: **EU**, **RU**, **NZ**, **SA**, **IN** ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **915 MHz** - **US**, **CA**, **AU**, **KR**, **IL** .<br>
<br>

### Recommended

Number|Part|Qty|Picture|Source
---|---|---|---|--- 
3|DuPont 4pin 1mm to 2.54mm adapter cable|1|![](https://github.com/lyusupov/SoftRF/blob/master/documents/images/bom/4ph1mm254mm.jpg)|[AliExpress](https://s.click.aliexpress.com/e/_DksASpH)
4|Antenna <br>868 MHz <sup>4</sup>|1|![](https://github.com/lyusupov/SoftRF/blob/master/documents/images/bom/ant1.jpg)|[EBay](http://www.ebay.com/itm/868mhz-antenna-868-mhz-WHIP-ANTENNA-Ham-Radio-long-range-transceiver-RF-Solution-/262595176897)<br>[AliExpress 1](https://www.aliexpress.com/item/868MHz-whip-wireless-antenna-RF-Solution-antenna-SMA-Male-1pcs/32811207766.html)&nbsp;[2](https://www.aliexpress.com/item/Antenna-868-Mhz-3dbi-Rubber-antenna-with-SMA-Plug-straight-connector/1553321879.html)
5|Bosch BMP280 pressure sensor|1|![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/bom/bmp-280.jpg)|[AliExpress](http://s.click.aliexpress.com/e/Ole590MC)<br>

<sup>4</sup> - **868 MHz** variant is applicable for these world regions: **EU**, **RU**, **NZ**, **SA**, **IN** ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **915 MHz** - **US**, **CA**, **AU**, **IL**, **KR** .<br>
<br>

### Optional

Number|Part|Qty|Picture|Source
---|---|---|---|--- 
6|868 MHz SMA dipole antenna&nbsp;<sup>5</sup>|1|![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/bom/ant_868_1.jpg)|[AliExpress](https://www.aliexpress.com/item/32811191641.html)
7|micro SD card|1|<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/bom/microSD.jpg" height="188" width="252">|[AliExpress](https://s.click.aliexpress.com/e/_DEFhJuh)
8|LilyGO&#174; T-Dongle|1|![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/bom/t-dongle-3.jpg)|[AliExpress](https://s.click.aliexpress.com/e/_AEPlEb)
9|MAX3232 RS232<br>TTL adapter|1|<img src="https://github.com/lyusupov/SoftRF/blob/master/documents/images/bom/max3232.jpg" height="260" width="300">|[AliExpress](https://www.aliexpress.com/item/-/32968604067.html)
10|Bluetooth<br>HC-05|1|<img src="https://github.com/lyusupov/SoftRF/blob/master/documents/images/bom/hc05.jpg" width="300">|[AliExpress](https://www.aliexpress.com/item/-/32995406065.html)

<sup>5</sup> - **868 MHz** variant is applicable for these world regions: **EU**, **RU**, **NZ**, **SA**, **IN** ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **915 MHz** - **US**, **CA**, **AU**, **IL**, **KR** .<br>

<br>

## Wiring

### GNSS

LilyGO&#174; T3-STM32|GNSS module
---|---
GND|<p align="center">GND</p>
3V3|<p align="center">VCC</p>
PA2|<p align="center">RXD</p>
PA3|<p align="center">TXD</p>
PB5|<p align="center">PPS</p>

**Signal levels**: 3.3 Volt<br>
**Transfer settings**: 9600 bps, 8N1<br>

### Sensor

LilyGO&#174; T3-STM32|BMP280 module
---|--- 
3V3|<p align="center">VCC</p>
GND|<p align="center">GND</p>
PB8|<p align="center">SCL</p> 
PB7|<p align="center">SDA</p> 

> [!WARNING]  
> Reported pressure altitude value may deviate from true value at any time.

<br>

## Quick start

TBD

## Settings

[<img src="https://github.com/lyusupov/SoftRF/blob/master/documents/images/SoftRF_Tool-7.jpg" width="600" height="444">](https://github.com/lyusupov/SoftRF/wiki/SoftRF-Configuration-Tool)

Procedure of settings change is very similar to that the [Dongle Edition has](https://github.com/lyusupov/SoftRF/wiki/Dongle-settings).<br>
Settings description is located [there](https://github.com/lyusupov/SoftRF/wiki/Settings).

<br>

## OLED display

Even though the built-in OLED display is not bright enough to operate against direct sun light - it is still very useful to monitor the device status.

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Balkan-8.jpg)

<br>

One cat use `BOOT` button to flip display screens.

<br>

## LEDs

When unit is **On**:<br>

* steady green LED indicates unit power on status ;
* flashing green LED indicates low battery charge level.

When unit is **Off**:<br>

* red LED indicates charging status.

<br>

## Battery life

Current consumption from 3.7 Volt battery:

Mode|Average current
---|--- 
Active|<p align="center">45 mA</p>

Operating time from a full charge depends on your actual battery capacity.

<br>

## Enclosure

LilyGO&#174; T3-STM32 is a member of **T3 family** of LilyGO products.<br>
It means that the STM32 board has almost the same dimensions and components layout as other members of **T3 family** do.<br>
Highly likely that an enclosure for ESP32 version of T3 will fit to the STM32 one.<br>

One can find a 3D printable enclosure for the **T3 family** by doing a web search: https://www.google.com/search?q=LilyGO+T3+case

<br>

## Optional equipment

### SkyView

[**SkyView EZ**](https://github.com/lyusupov/SoftRF/wiki/SkyView-EZ) ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg) is a DIY companion device for **SoftRF Labubu Edition**.

<p>&nbsp;&nbsp;&nbsp;<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/skyview-29-holder.jpg" height="296" width="243"></p>

<br>

### **SoftRF** [**WebTop USB**](https://github.com/lyusupov/SoftRF/wiki/WebTop-USB) (USB to Wi-Fi adapter) ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg)

<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/WebTop-8.jpg" width="500"><br>

<br>

## Additional information

1. [LilyGO&#174; T3-STM32 on GitHub](https://github.com/Xinyuan-LilyGO/T3-STM32)
2. [LilyGO&#174; T3-STM32 schematic](https://github.com/Xinyuan-LilyGO/T3-STM32/blob/master/hardware/T3_STM32%20V1.0%2024-07-30.pdf)

