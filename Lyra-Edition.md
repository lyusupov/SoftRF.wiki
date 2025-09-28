![](https://www.luckfox.com/image/catalog/development-board/Luckfox-Lyra-Zero-W/Luckfox-Lyra-Zero-W-details-1.jpg)

* [Specifications](https://github.com/lyusupov/SoftRF/wiki/Lyra-Edition#specifications)
* [Compatibility](https://github.com/lyusupov/SoftRF/wiki/Lyra-Edition#compatibility-3)
* [Use cases](https://github.com/lyusupov/SoftRF/wiki/Lyra-Edition#use-cases)
* [Disclaimer](https://github.com/lyusupov/SoftRF/wiki/Lyra-Edition#disclaimer)
* [Bill of materials](https://github.com/lyusupov/SoftRF/wiki/Lyra-Edition#bill-of-materials)
    * [Required](https://github.com/lyusupov/SoftRF/wiki/Lyra-Edition#required)
* [Quick start](https://github.com/lyusupov/SoftRF/wiki/Lyra-Edition#quick-start)
* [Settings](https://github.com/lyusupov/SoftRF/wiki/Lyra-Edition#settings)

<br>

**Lyra Edition** is a successor of SoftRF [**Raspberry Edition**](https://github.com/lyusupov/SoftRF/wiki/Raspberry-Edition).

It is supposed to require minimal skills from a builder to begin with and gives an opportunity to evaluate if the SoftRF technology is appropriate for your needs.

The **Lyra** is based upon third-party's hardware

1. [**Luckfox&#174; Lyra Zero W**](https://github.com/lyusupov/SoftRF/wiki/Lyra-Edition#required)

<img src="https://www.luckfox.com/image/cache/catalog/development-board/Luckfox-Lyra-Zero-W/Luckfox-Lyra-Zero-W-1-550x550w.jpg" width="400">

2. [**Waveshare&#174;SX1262 LoRaWAN/GNSS HAT**](https://github.com/lyusupov/SoftRF/wiki/Lyra-Edition#required) 

<img src="https://www.waveshare.com/img/devkit/accBoard/SX1262-868-915M-LoRaWAN-HAT/SX1262-868-915M-LoRaWAN-HAT-details-1.jpg" width="400">

<br>
<br>

## Specifications

Component|Data
---|---
Processor(s)|3 x 32-bit Cortex A7 @ 1.2 GHz<br> 1 x 32-bit Cortex-M0
Memory|512MB DDR3
sub-1GHz radio|Semtech SX1262
GNSS|Quectel L76K
Wi-Fi|2.4GHz Wi-Fi 6
Bluetooth|Bluetooth 5.2 / BLE
Display|MIPI interface (2-lane, 22-pin)
USB|Original USB OTG 2.0 × 1 HUB expanded USB HOST 2.0 × 2
GPIO|28 × Rockchip Matrix IO pins
Int. storage|256MB of SPI NAND FLASH
Ext. storage|micro-SD card adapter
Operating System|Buildroot or Ubuntu 22.04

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

## Use cases

Similar to that the SoftRF [**Raspberry Edition**](https://github.com/lyusupov/SoftRF/wiki/Raspberry-Edition#use-cases) has.

<br>

## Disclaimer

SoftRF firmware for Lyra Edition is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  

In general a lot of Chinese DIY electronics manufacturers are known to behave this way:
* sometimes they may not apply necessary **Q.C.** before releasing of a product from factory ;
* they may arbitrary change schematics and electronic components from one batch to the next one.

Author of SoftRF firmware:
* will reject any hardware related claims associated with Luckfox&#174; Lyra Zero W and Waveshare&#174;SX1262 LoRaWAN/GNSS HAT products. Ask for support from seller or manufacturer ;
* reserves the right to suspend or terminate support of Luckfox&#174; Lyra Zero W and Waveshare&#174;SX1262 LoRaWAN/GNSS HAT in the firmware at any time.

For the time being ( Sep'25 ) there were **no** critical hardware issues reported for current version of the Lyra Zero W and LoRaWAN/GNSS HAT products. However things my change over the time...<br>
If you have issues with bringing up your new Luckfox&#174; Lyra Zero W and Waveshare&#174;SX1262 LoRaWAN/GNSS HAT or just not happy with these products - be prepared to execute your Purchase Protection plan.

<br>

## Bill of materials

### Required

Number|Part|Qty|Picture|Source
---|---|---|---|--- 
1|Luckfox&#174; Lyra Zero W|1|![](https://www.luckfox.com/image/cache/catalog/development-board/Luckfox-Lyra-Zero-W/Luckfox-Lyra-Zero-W-2-550x550w.jpg)|[Luckfox&nbsp;Store](https://www.luckfox.com/Luckfox-Lyra-Zero-W)
2|Waveshare&#174;SX1262 LoRaWAN/GNSS HAT&nbsp;<sup>2</sup>|1|![](https://www.waveshare.com/media/catalog/product/cache/1/image/800x800/9df78eab33525d08d6e5fb8d27136e95/s/x/sx1262-868-915m-lorawan-gnss-hat-1.jpg)|[Waveshare&nbsp;Store](https://www.waveshare.com/sx1262-lorawan-hat.htm?sku=24654)

<sup>2</sup> - **868 MHz** variant is applicable for these world regions: **EU**, **RU**, **NZ**, **SA**, **IN** ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **915 MHz** - **US**, **CA**, **AU**, **KR**, **IL**.<br>

<br>

## Quick start

Use Luckfox Wiki to become familiar with the product: https://wiki.luckfox.com/Luckfox-Lyra-Zero-W

Wi-Fi configuration is explained on this page: https://wiki.luckfox.com/Luckfox-Lyra/Luckfox-Lyra-Zero-W/WIFI-BT

For the time being users of Lyra Edition should [build and install the **SoftRF** application](https://github.com/lyusupov/SoftRF/tree/master/software/firmware/source#luckfox-lyra) by themselves.

Once the application has started - it's WebUI is available at TCP port 8081.<br>
Example of such URL is: http://luckfox:8081<br>

<br>

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Lyra-1.jpg)

<br>

## Settings

Description of Web UI settings is located [here](https://github.com/lyusupov/SoftRF/wiki/Settings).

The settings gets stored in a local **EEPROM.bin** file.<br>
To get positive effect after applying of new settings - please, restart the **SoftRF** application manually.

<!--
<img width="536" height="349" alt="Image" src="https://github.com/user-attachments/assets/95e527fc-9059-47f5-ad53-1498f2958385" />
-->

<br>


