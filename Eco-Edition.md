<img src="https://www.lilygo.cc/cdn/shop/files/LILYGO-LORA_2.jpg" width="600" height="600">

* [Compatibility](https://github.com/lyusupov/SoftRF/wiki/Eco-Edition#compatibility-1)
* [Disclaimer](https://github.com/lyusupov/SoftRF/wiki/Eco-Edition#disclaimer)
* [Bill of materials](https://github.com/lyusupov/SoftRF/wiki/Eco-Edition#bill-of-materials)
    * [Required](https://github.com/lyusupov/SoftRF/wiki/Eco-Edition#required)
    * [Recommended](https://github.com/lyusupov/SoftRF/wiki/Eco-Edition#recommended)
    * [Optional](https://github.com/lyusupov/SoftRF/wiki/Eco-Edition#optional)
* [Wiring](https://github.com/lyusupov/SoftRF/wiki/Eco-Edition#wiring)
* [Firmware](https://github.com/lyusupov/SoftRF/wiki/Eco-Edition#firmware)
* [Settings](https://github.com/lyusupov/SoftRF/wiki/Eco-Edition#settings)
* [Buttons](https://github.com/lyusupov/SoftRF/wiki/Eco-Edition#buttons)

* [**Duo Concept**](https://github.com/lyusupov/SoftRF/wiki/Eco-Edition#duo-concept) ![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/hot_icon.jpg)

<br>

Word **Eco** in the name of this SoftRF Edition stands for
* Economy or
* Ecology

\- whatever you like more.

It is based on a small module that aims for a money saving at purchase time and applying less harm on the ecology when the device will be disposed at the end of it's life cycle.

> [!IMPORTANT]
> **Purpose of this SoftRF Edition is NOT for new users!**<br> Either [Badge](https://github.com/lyusupov/SoftRF/wiki/Badge-Edition), [Prime Mk II](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkII), [Prime Mk III](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkIII), [Dongle](https://github.com/lyusupov/SoftRF/wiki/Dongle-Edition) or [Card](https://github.com/lyusupov/SoftRF/wiki/Card-Edition) Editions are recommended for a new user to begin with.

**Eco Edition** is for those of **current** SoftRF users who are already familiar with other devices and ready to spend own time and efforts to evaluate if the LilyGO&#174; T-Lora C6 module works appropriately for his or her needs.<br>
<br>
The **Eco** is based upon third-party's hardware - [**LilyGO&#174; T-Lora C6**](https://github.com/lyusupov/SoftRF/wiki/Eco-Edition#required) module, which is available for direct purchase from manufacturer at more or less reasonable price (18+ USD).<br>
<img src="https://cdn.shopify.com/s/files/1/0617/7190/7253/files/H725_08.jpg" width="600" height="600">

The **LilyGO&#174; T-Lora C6** module is an example of cutting edge technology. It contains:
* Espressif ESP32-C6-MINI-1 module
    * High performance 32-bit [RISC-V](https://en.wikipedia.org/wiki/RISC-V) CPU, up to 160 MHz,[[13]](https://en.wikipedia.org/wiki/ESP32#cite_note-13) implementing RV32IMAC
    * Low power 32-bit RISC-V CPU, up to 20 MHz, implementing RV32IMAC
    * 512 KiB SRAM and 320 KiB ROM
    * 4 MB FLASH memory
    * [IEEE 802.11ax](https://en.wikipedia.org/wiki/IEEE_802.11ax) (Wi-Fi 6) on 2.4 GHz, supporting 20 MHz bandwidth in 11ax mode, 20 or 40 MHz bandwidth in 11b/g/n mode
    * [IEEE 802.15.4](https://en.wikipedia.org/wiki/IEEE_802.15.4) ([Thread](https://en.wikipedia.org/wiki/Thread_(network_protocol)) + [Zigbee](https://en.wikipedia.org/wiki/Zigbee))
    * Bluetooth 5.3 (LE)
* Semtech SX1262 Long Range Low Power sub-1GHz RF Transceiver
* Type-C USB power and data port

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

<sup>1</sup> - it is necessary for a reader to distinguish the difference between statement "**compatible**"
and statement "**fully compatible**".<br>
&nbsp;&nbsp;&nbsp;&nbsp; SoftRF implements only a reasonable minimum of the protocols specs.
No "bells and whistles" so far.

## Disclaimer

Source code of SoftRF firmware for Eco Edition is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.

Author of SoftRF firmware:
- will reject any hardware related claims associated with LilyGO&#174; T-Lora C6 module. Ask for support from seller or manufacturer ;
- reserves the right to suspend or terminate support of LilyGO&#174; T-Lora C6 in the firmware at any time.

For the time being ( Jul '24 ) there were **no** critical hardware issues reported for current version of the LilyGO&#174; T-Lora C6 module. However things my change over the time...<br>
If you have issues with bringing up your new T-Lora C6 or just not happy with the board - be prepared to execute your Purchase Protection plan.

## Bill of materials

### Required

Number|Part|Qty|Picture|Source
---|---|---|---|--- 
1|LilyGO&#174;<br>T-Lora C6&nbsp;<sup>2</sup>|1|![](https://cdn.shopify.com/s/files/1/0617/7190/7253/files/lilygo-lotac6.jpg)|[AliExpress](https://s.click.aliexpress.com/e/_DCDqueL)<!--&nbsp;[2](https://www.aliexpress.com/item/3256805572571108.html)&nbsp;[3](https://www.aliexpress.com/item/3256805511495839.html)--><br>[LilyGO&nbsp;Store](https://www.lilygo.cc/products/t-lora-c6)
2|Quectel L80<br>GPS module|1|<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/Uni-gnss-7.jpg" height="264" width="380">|[AliExpress](https://www.aliexpress.com/item/1005005714697574.html)

<sup>2</sup> - **868 MHz** variant is applicable for these world regions: **EU**, **RU**, **NZ**, **SA**, **IN** ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **915 MHz** - **US**, **CA**, **AU**, **KR**, **IL** ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **433 MHz** - **CN** .<br>

<br>

### Recommended

There is an option to lift the black plastic cover of the LilyGO&#174; T-Lora C6 up,
then substitute the built-in sub-1GHz antenna with an external one.

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/bom/t3c6-3.jpg)

Number|Part|Qty|Picture|Source
---|---|---|---|---
3|SMA female to MHF3 adapter|1|![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/bom/mhf3.jpg)|[AliExpress](https://www.aliexpress.com/item/1005006116783829.html)<br>
4|868 MHz SMA dipole antenna&nbsp;<sup>3</sup>|1|![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/bom/ant_868_1.jpg)|[AliExpress](https://www.aliexpress.com/item/32811191641.html)
5|Antenna <br>868 MHz <sup>3</sup>|1|![](https://github.com/lyusupov/SoftRF/blob/master/documents/images/bom/ant1.jpg)|[EBay](http://www.ebay.com/itm/868mhz-antenna-868-mhz-WHIP-ANTENNA-Ham-Radio-long-range-transceiver-RF-Solution-/262595176897)<br>[AliExpress 1](https://www.aliexpress.com/item/868MHz-whip-wireless-antenna-RF-Solution-antenna-SMA-Male-1pcs/32811207766.html)&nbsp;[2](https://www.aliexpress.com/item/Antenna-868-Mhz-3dbi-Rubber-antenna-with-SMA-Plug-straight-connector/1553321879.html)
6|Bosch BMP280 pressure sensor|1|![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/bom/bmp-280.jpg)|[AliExpress](http://s.click.aliexpress.com/e/Ole590MC)<br>

<sup>3</sup> - **868 MHz** variant is applicable for these world regions: **EU**, **RU**, **NZ**, **SA**, **IN** ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **915 MHz** - **US**, **CA**, **AU**, **KR**, **IL** ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **433 MHz** - **CN** .<br>

<br>

### Optional

Number|Part|Qty|Picture|Source
---|---|---|---|---
7|MAX3232 RS232<br>TTL adapter|1|<img src="https://github.com/lyusupov/SoftRF/blob/master/documents/images/bom/max3232.jpg" height="260" width="300">|[AliExpress](https://www.aliexpress.com/item/-/32968604067.html)

<br>
<br>

## Wiring

![](https://cdn.shopify.com/s/files/1/0617/7190/7253/files/T-LORAC6.jpg)

### GNSS

LilyGO&#174; T-Lora C6|Quectel L80
---|---
GND|<p align="center">GND</p>
3V3|<p align="center">VCC</p>
TXD|<p align="center">RXD1</p>
RXD|<p align="center">TXD1</p>
IO 19|<p align="center">1PPS</p>
3V3|<p align="center">V_BCKP</p>

**Signal levels**: 3.3 Volt<br>
**Connection settings**: 9600 bps, 8N1<br>

### Sensor wiring (optional)

LilyGO&#174; T-Lora C6|Bosch BMP280
---|--- 
GND|<p align="center">GND</p>
3V3|<p align="center">VCC</p>
IO 8|<p align="center">SDA</p> 
IO 9|<p align="center">SCL</p> 

> [!WARNING]  
> Reported pressure altitude value may deviate from true value at any time.

<br>

## Firmware

Users of **Eco Edition** should [build and install the SoftRF firmware](https://github.com/lyusupov/SoftRF/tree/master/software/firmware/source#esp32) by themselves.<br>
Use `Minimal SPIFFS` partition scheme and enable `USB CDC On Boot` option.

## Settings

Description of Web UI settings is located [here](https://github.com/lyusupov/SoftRF/wiki/Settings).

## Buttons

### BOOT button function

When unit is **Off**:<br>
- press and release BOOT button to turn the unit **On**.

When unit is **On**:<br>

Button(s)|Function
---|---
BOOT|press and keep holding BOOT button for 2-3 seconds to turn the unit **Off**
BOOT with RESET|enter into Espressif Service Mode

<br>

# Duo Concept

The **Duo** is a successor of SoftRF [**Octave Concept**](https://github.com/lyusupov/SoftRF/wiki/Octave-Concept).

It uses 2 instances of [**Eco Edition**](https://github.com/lyusupov/SoftRF/wiki/Eco-Edition) to either:
- operate 2 radio protocols at the same time or
- use one out of two sub-1GHz radio paths to transmit only and the second one - to receive only.

![](https://github.com/lyusupov/SoftRF/blob/master/documents/images/duo-6.jpg)

<br>

Unlike [**Octave Edition**](https://github.com/lyusupov/SoftRF/wiki/Octave-Concept) , the **Duo** has built-in Wi-Fi and Bluetooth LE components in each module.

One can use the Duo's WebUI to select
* an appropriate radio protocol and 
* NMEA data output over built-in Bluetooth LE port

![](https://github.com/lyusupov/SoftRF/blob/master/documents/images/duo-2.jpg)

<br>

Then the **Duo** will appear in the XCSoar device selection menu

![](https://github.com/lyusupov/SoftRF/blob/master/documents/images/duo-3.jpg)

<br>

The picture below indicates that two proper NMEA flows are accepted by XCSoar as valid data sources

![](https://github.com/lyusupov/SoftRF/blob/master/documents/images/duo-4.jpg)

The radar screen is able to show air traffic that comes over two different radio protocols

![](https://github.com/lyusupov/SoftRF/blob/master/documents/images/duo-5.jpg)

## Epilogue

We remind to everyone that the **Duo** is a concept which purpose is to meet our own goals.<br>

No doubts that there are only a few individuals in the world that have a wish and sufficient skills level to build the device by themselves. We are pretty much sure that supplied materials, such as:
* idea
* picture
* [SoftRF source code](https://github.com/lyusupov/SoftRF/blob/master/software/firmware/source/SoftRF/src/platform/iomap/LilyGO_T3C6.h)

&nbsp;are sufficient for an experienced user to reproduce the design.

For the rest of the world we recommend to use multiple SoftRF [**Dongle Edition**](https://github.com/lyusupov/SoftRF/wiki/Dongle-Edition) devices to achieve the multi-protocol operation.

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Octave-5.jpg)
