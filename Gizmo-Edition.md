* [Compatibility](https://github.com/lyusupov/SoftRF/wiki/Gizmo-Edition#compatibility-1)
* [Gizmo vs Midi](https://github.com/lyusupov/SoftRF/wiki/Gizmo-Edition#gizmo-vs-midi)
* [Use cases](https://github.com/lyusupov/SoftRF/wiki/Gizmo-Edition#use-cases)
* [Disclaimer](https://github.com/lyusupov/SoftRF/wiki/Gizmo-Edition#disclaimer)

<br>

**Gizmo Edition** is a variant of [SoftRF](https://github.com/lyusupov/SoftRF) DIY GA proximity awareness device been implemented in a small, lightweight board form factor.

It is supposed to require minimal skills from a builder to begin with and gives an opportunity to evaluate if the SoftRF technology is appropriate for your needs.<br>
<br>
The **Gizmo** is based upon third-party's hardware - [**Elecrow&#174; ThinkNode M2**](https://github.com/lyusupov/SoftRF/wiki/Handheld-Edition#required) board, which is available for direct purchase from manufacturer at more or less reasonable price (40+ USD).<br>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://www.elecrow.com/media/catalog/product/cache/1917af0aa5ac872287906ce8b861b1aa/s/i/size_of_thinknode-m2_for_meshtastic_with_case_1.jpg" width="600">


**ThinkNode M2** is:
* a multipurpose ,
* DIY-friendly ,
* low power ,
* lightweight

\- LoRaWAN GNSS assets tracker board.<br>
<br>
The **ThinkNode M2** is an example of cutting edge technology. It contains:
* Espressif ESP32-S3FN8 SoC ;
* Semtech SX1262 Long Range Low Power RF Transceiver ;
* 0.96" 128x64 I<sup>2</sup>C OLED display

## Compatibility <sup>1</sup>

Type|Protocol|FLARM|OGN tracker|PilotAware|Skytraxx|SoftRF
---|---|---|---|---|---|---
Radio|FLARM AIR V6|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>|||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_yellow_32.png)</p>|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>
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

## Gizmo vs Midi

Edition|[Midi](https://github.com/lyusupov/SoftRF/wiki/Midi-Edition)|Gizmo|
---|---|---
First appearance|2023|2025
SoC|Espressif ESP32-S3|Espressif ESP32-S3
Flash memory|8 MB|4 MB
sub-1GHz radio|SX1262|SX1262
Battery|ext. Li-Ion|Li-Ion 1000 mAh
GNSS|built-in UC6580|ext. uBlox Neo-8
Display|built-in 0.96" TFT|built-in 0.96" OLED
USB|2.0 FS<br>`Client/Host|
Air pressure sensor|external BMP280|external BMP280

## Use cases

Same that the SoftRF [**Midi Edition**](https://github.com/lyusupov/SoftRF/wiki/Midi-Edition#use-cases) has.

## Disclaimer

SoftRF firmware for Gizmo Edition is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  

In general a lot of Chinese DIY electronics manufacturers are known to behave this way:
* sometimes they may not apply necessary **Q.C.** before releasing of a product from factory ;
* they may arbitrary change schematics and electronic components from one batch to the next one.

Author of SoftRF firmware:
* will reject any hardware related claims associated with Elecrow&#174; ThinkNode M2 product. Ask for support from seller or manufacturer ;
* reserves the right to suspend or terminate support of Elecrow&#174; ThinkNode M2 in the firmware at any time.

For the time being ( Apr'25 ) there were **no** critical hardware issues reported for current version of the ThinkNode M2 product. However things my change over the time...<br>
If you have issues with bringing up your new Elecrow&#174; ThinkNode M2 or just not happy with the board - be prepared to execute your Purchase Protection plan.
