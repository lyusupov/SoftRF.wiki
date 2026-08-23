![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/midi-9.jpg)

* [Compatibility](https://github.com/lyusupov/SoftRF/wiki/Midi-Edition#compatibility-1)
* [Midi vs Mini](https://github.com/lyusupov/SoftRF/wiki/Midi-Edition#midi-vs-mini)
* [Use cases](https://github.com/lyusupov/SoftRF/wiki/Midi-Edition#use-cases)
* [Disclaimer](https://github.com/lyusupov/SoftRF/wiki/Midi-Edition#disclaimer)
* [Bill of materials](https://github.com/lyusupov/SoftRF/wiki/Midi-Edition#bill-of-materials)
    * [Required](https://github.com/lyusupov/SoftRF/wiki/Midi-Edition#required)
    * [Recommended](https://github.com/lyusupov/SoftRF/wiki/Midi-Edition#recommended)
    * [Optional](https://github.com/lyusupov/SoftRF/wiki/Midi-Edition#optional)
* [Quick start](https://github.com/lyusupov/SoftRF/wiki/Midi-Edition#quick-start)
* [Settings](https://github.com/lyusupov/SoftRF/wiki/Midi-Edition#settings)
* [Buttons](https://github.com/lyusupov/SoftRF/wiki/Midi-Edition#buttons)
* [GNSS receiver](https://github.com/lyusupov/SoftRF/wiki/Midi-Edition#gnss-receiver)
* [Enclosure](https://github.com/lyusupov/SoftRF/wiki/Midi-Edition#enclosure)
* [Battery life](https://github.com/lyusupov/SoftRF/wiki/Midi-Edition#battery-life)
* [Optional equipment](https://github.com/lyusupov/SoftRF/wiki/Midi-Edition#optional-equipment)
* [Useful links](https://github.com/lyusupov/SoftRF/wiki/Midi-Edition#additional-information-on-wireless-tracker-board) 

<br>

**Midi Edition** is a successor of SoftRF [**Mini Edition**](https://github.com/lyusupov/SoftRF/wiki/Mini-Edition).

It is supposed to require minimal skills from a builder to begin with and gives an opportunity to evaluate if the SoftRF technology is appropriate for your needs.<br>
<br>
The **Midi** is based upon third-party's hardware - [**Heltec Wireless Tracker**](https://github.com/lyusupov/SoftRF/wiki/Midi-Edition#required) board, which is available for direct purchase from manufacturer at more or less reasonable price (20+ USD).<br>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://heltec.org/wp-content/uploads/2023/06/tracker-1.png" width="600" height="600">


**Wireless Tracker** is:
* a multipurpose ,
* DIY-friendly ,
* low power ,
* lightweight

\- LoRaWAN GNSS assets tracker board.<br>
<br>
The **Wireless Tracker** is an example of cutting edge technology. It contains:
* Espressif ESP32-S3FN8 SoC ;
* Semtech SX1262 Long Range Low Power RF Transceiver ;
* UniCore UC6580 L1 + L5/L2 bands GNSS receiver; it supports GPS, GLONASS, BDS, Galileo, NAVIC, QZSS ;
* 0.96" 160x80 SPI TFT display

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

## Midi vs Mini

This is a picture of [**Mini**](https://github.com/lyusupov/SoftRF/wiki/Mini-Edition) and **Midi** Editions, side by side.

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/midi-1.jpg)

<br>

One can see that the new Edition is a little bit bigger than the **Mini**, that's why it's name is **Midi**.

<br>

Edition|[Mini](https://github.com/lyusupov/SoftRF/wiki/Mini-Edition)|Midi|
---|---|---
First appearance|2020|**2023**
SoC|Cypress PSoC 4100S|Espressif ESP32-**S3**
Flash memory|128 KB|**`8 MB`**
SRAM|16 KB|**`512 KB`**
Wi-Fi||`802.11 b/g/n`
Bluetooth|external LE (HM-10)|`5 LE`
sub-1GHz radio|SX1262|SX1262
Battery|ext. Li-Ion|ext. Li-Ion
GNSS|GK9501 or AT6558|**`UC6580`**
Display|built-in 0.96" OLED|built-in 0.96" `TFT`
USB||**`2.0 FS`**<br>**`Client/Host`**
Air pressure sensor|external BMP280|external BMP280

## Use cases

Same that the SoftRF [**Mini Edition**](https://github.com/lyusupov/SoftRF/wiki/Mini-Edition#use-cases) has.

## Disclaimer

SoftRF firmware for Midi Edition is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  

In general a lot of Chinese DIY electronics manufacturers are known to behave this way:
- sometimes they may not apply necessary **Q.C.** before releasing of a product from factory ;
- they may arbitrary change schematics and electronic components from one batch to the next one ;
- they may terminate manufacturing of a board just few months after initial production.

Author of SoftRF firmware:
- will reject any hardware related claims associated with Heltec Wireless Tracker development kit. Ask for support from seller or manufacturer ;
- reserves the right to suspend or terminate support of Heltec Wireless Tracker in the firmware at any time.

For the time being ( August '23 ) there were **no** critical hardware issues reported for current version of the Wireless Tracker kit. However things my change over the time...<br>
If you have issues with bringing up your new Heltec Wireless Tracker or just not happy with the board - be prepared to execute your Purchase Protection plan.

## Bill of materials

### Required

Number|Part|Qty|Picture|Source
---|---|---|---|--- 
1|Heltec<br>Wireless Tracker&nbsp;<sup>2</sup>&nbsp;<sup>3</sup>|1|![](https://heltec.org/wp-content/uploads/2023/06/tracker-3.png)|[AliExpress 1](https://s.click.aliexpress.com/e/_DkKXOFn)&nbsp;[2](https://www.aliexpress.com/item/3256805572571108.html)&nbsp;[3](https://www.aliexpress.com/item/3256805511495839.html)<br>[Amazon](https://www.amazon.com/MakerFocus-Integrate-Bluetooth-Development-Intelligent/dp/B0CG1GG1LQ)


<sup>2</sup> - **868 MHz** variant is applicable for these world regions: **EU**, **RU**, **NZ**, **SA**, **IN** ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **915 MHz** - **US**, **CA**, **AU**, **KR**, **IL** ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **433 MHz** - **CN** .<br>
<sup>3</sup> - **SoftRF** firmware is designed to work with versions **V1.0** and **V1.1** of the Heltec Wireless Tracker. Other versions may or may not work.<br>
<br>

### Recommended

Number|Part|Qty|Picture|Source
---|---|---|---|---
2|SMA female to uFL adapter|1|![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/bom/SMA-IPEX.jpg)|[AliExpress](https://s.click.aliexpress.com/e/_AZ3TLT)<br>
3|868 MHz SMA dipole antenna&nbsp;<sup>4</sup>|1|![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/bom/ant_868_1.jpg)|[AliExpress](https://www.aliexpress.com/item/32811191641.html)
4|Antenna <br>868 MHz <sup>4</sup>|1|![](https://github.com/lyusupov/SoftRF/blob/master/documents/images/bom/ant1.jpg)|[EBay](http://www.ebay.com/itm/868mhz-antenna-868-mhz-WHIP-ANTENNA-Ham-Radio-long-range-transceiver-RF-Solution-/262595176897)<br>[AliExpress 1](https://www.aliexpress.com/item/868MHz-whip-wireless-antenna-RF-Solution-antenna-SMA-Male-1pcs/32811207766.html)&nbsp;[2](https://www.aliexpress.com/item/Antenna-868-Mhz-3dbi-Rubber-antenna-with-SMA-Plug-straight-connector/1553321879.html)
5|602248 560mAh Li-Po battery with JST 1.25mm 2pin connector|1|![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/bom/JST125-602248.jpg)|[AliExpress](https://s.click.aliexpress.com/e/_AcmEAN)<br>
6|Bosch BMP280 pressure sensor|1|![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/bom/bmp-280.jpg)|[AliExpress](http://s.click.aliexpress.com/e/Ole590MC)<br>

<sup>4</sup> - **868 MHz** variant is applicable for these world regions: **EU**, **RU**, **NZ**, **SA**, **IN** ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **915 MHz** - **US**, **CA**, **AU**, **KR**, **IL** ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **433 MHz** - **CN** .<br>

<br>

### Optional

Number|Part|Qty|Picture|Source
---|---|---|---|---
7|MAX3232 RS232<br>TTL adapter|1|<img src="https://github.com/lyusupov/SoftRF/blob/master/documents/images/bom/max3232.jpg" height="260" width="300">|[AliExpress](https://www.aliexpress.com/item/-/32968604067.html)
8|Bluetooth<br>HC-05|1|<img src="https://github.com/lyusupov/SoftRF/blob/master/documents/images/bom/hc05.jpg" width="300">|[AliExpress](https://www.aliexpress.com/item/-/32995406065.html)

<br>

## Quick start

Use [these instructions](https://github.com/lyusupov/SoftRF/wiki/Midi-Edition.-Quick-start) to start operating with your delivered **Midi Edition** board.

## Settings

Description of Web UI settings is located [here](https://github.com/lyusupov/SoftRF/wiki/Settings).

## Buttons

### USER button function

When unit is **Off**:<br>
- press and release USER button to turn the unit **On**.

When unit is **On**:<br>

Button(s)|Function
---|---
USER|press and keep holding USER button for 2-3 seconds to turn the unit **Off**<br><br><img src="https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/midi-7.jpg" width="300">
USER with RESET|enter into Espressif Service Mode
USER short after RESET|enter into [bootloader](https://github.com/lyusupov/tinyuf2/tree/master/ports/espressif) mode

<br>

## GNSS receiver

The Heltec Wireless Tracker board is supplied with built-in GNSS module based on UniCore UC6580 chip.

<!-- ![](https://en.unicorecomm.com/assets/upload/image/UC65802.png) -->
<img src="https://en.unicore.com/uploads/image/20231116/16/gps-chips.webp">

<br>

A user may see the GNSS receiver model on a WebUI page:

<br>

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/midi-5.jpg)

<br>

One may try [**this page**](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkIII.-GNSS-troubleshooting) out **to troubleshoot** the GNSS related issues if any.

<img src="https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/midi-4.jpg" width="400">

<br>

## Enclosure

![](https://img.thingiverse.com/cdn-cgi/image/fit=contain,quality=90,width=863,height=486/https://cdn.thingiverse.com/assets/a1/a0/0c/95/f5/large_display_1819658d-3c37-4aec-9d00-5215a14f1ab9.jpg)

<br>

STL files of this enclosure are [available on Thingiverse](https://www.thingiverse.com/thing:6249907).

## Battery life

Current consumption from 3.7 Volt battery:

Mode|Average current (mA)
---|--- 
Active|<p align="center">130</p>
Sleep|<p align="center">0.02</p> 

Operating time from a full charge depends on your actual battery capacity.

When battery charge level is getting low - the white LED will start flashing to indicate that charging is necessary.<br>
When battery charge level is almost "zero" - the system will indicate "**LOW BAT**" message on TFT display for a few seconds then the device will enter into low power (`deep sleep`) mode.

<img src="https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/midi-8.jpg" width="400">

## Optional equipment

### Sensor wiring

HTIT-Tracker|BMP280
---|--- 
GND|<p align="center">GND</p>
Vext|<p align="center">VCC</p>
GPIO 6|<p align="center">SDA</p> 
GPIO 7|<p align="center">SCL</p> 

> [!WARNING]  
> Reported pressure altitude value may deviate from true value at any time.

<br>

### Serial port

There is an option to connect an external RS-232C device to UART pins of the Heltec Wireless Tracker MCU.

Function|Pin
---|---
**Tx**D|GPIO 43
**Rx**D|GPIO 44

**Signal levels**: 3.3 Volt<br>
**Connection settings**: 38400 bps, 8N1<br>

You can use the WebUI [Settings page](https://github.com/lyusupov/SoftRF/wiki/Settings#nmea-output) to redirect NMEA/GDL90/D1090 output onto the Serial port/pins.

When wired RS232 connection to some legacy NMEA or GDL90 equipment is necessary - one may consider to use this type of adapters.<br>

<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/bom/max3232.jpg" height="260" width="300">

<br>
<br>

Heltec Wireless Tracker is a Bluetooth **LE only** device. To maintain compatibility with:
* old Android _(4.2 or less)_ smartphones/tablets
* [Naviter Oudie](https://github.com/ivonovak/SoftRF-Naviter-Oudie)

one may consider to purchase an HC-05 Bluetooth **Classic** module as well.<br>

<img src="https://github.com/lyusupov/SoftRF/blob/master/documents/images/bom/hc05.jpg" width="300">

<br>
<br>

### SkyView

[**SkyView EZ**](https://github.com/lyusupov/SoftRF/wiki/SkyView-EZ) ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg) is a DIY companion device for **SoftRF Midi Edition**.

<p>&nbsp;&nbsp;&nbsp;<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/skyview-29-holder.jpg" height="296" width="243"></p>

<br>

[**SkyView Pico**](https://github.com/lyusupov/SoftRF/wiki/SkyView-Pico)

<p>&nbsp;&nbsp;&nbsp;<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/skyview-46.jpg" height="347" width="243"></p>

<br>

## Additional information on Wireless Tracker board

1. [Heltec product info](https://heltec.org/project/wireless-tracker/)
2. [Video](https://www.amazon.com/live/video/094d6ae3792f4dee88daf29bf398fd4a)
3. Schematics: [V1.0](https://resource.heltec.cn/download/Wireless_Tracker/Wireless_Tacker1.0/HTIT-Tracker_V0.3.pdf)&nbsp; , &nbsp;[V1.1](https://resource.heltec.cn/download/Wireless_Tracker/Wireless_Tacker1.1/HTIT-Tracker_V0.5.pdf)&nbsp; , &nbsp;[V2.3](https://resource.heltec.cn/download/Wireless_Tracker_V2/Schematic/HTIT-Tracker_V2.3.pdf)&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg)

<br>
