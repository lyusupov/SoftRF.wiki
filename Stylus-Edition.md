
<img width="600" src="https://lilygo.cc/cdn/shop/files/LILYGO-T-Impulse-Plus_5.jpg" />

* [Compatibility](https://github.com/lyusupov/SoftRF/wiki/Stylus-Edition#compatibility-1)
* [Stylus vs Bracelet](https://github.com/lyusupov/SoftRF/wiki/Stylus-Edition#card-mark-ii-vs-card)
* [Disclaimer](https://github.com/lyusupov/SoftRF/wiki/Stylus-Edition#disclaimer)
* [Bill of materials](https://github.com/lyusupov/SoftRF/wiki/Stylus-Edition#bill-of-materials)

<br>

**Stylus Edition** is a successor of SoftRF [**Bracelet Edition**](https://github.com/lyusupov/SoftRF/wiki/Bracelet-Edition).

It is supposed to require minimal skills from a builder to begin with and gives an opportunity to evaluate if the SoftRF technology is appropriate for your needs.<br>

**Stylus Edition** is based on third-party's hardware - [**LilyGO&#174; T-Impulse Plus**](https://github.com/lyusupov/SoftRF/wiki/Stylus-Edition#bill-of-materials) product, which is available for direct purchase from manufacturer at more or less reasonable price (40+ USD).

<img width="600" src="https://cdn.shopify.com/s/files/1/0617/7190/7253/files/LILYGO-T-Impulse-Plus_2.jpg" />

The **T-Impulse Plus** is an example of cutting edge technology. It contains
* Nordic nRF52840 Low Power MCU
* Semtech SX1262 Long Range Low Power RF Transceiver **with TCXO** clock source
* Ublox MIA-M10Q GNSS Receiver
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
sub-1GHz antenna|internal, PCB|external, SMA
Display|0.49" OLED 64x32|0.49" OLED 64x32
Battery|Li-Ion 250 mAh|Li-Ion 200 mAh
GNSS receiver|Sony CXD5603GF|Ublox MIA-M10Q&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg)
USB|2.0 device|2.0 device
Sensors|TDK InvenSense ICM-20948 IMU|TDK InvenSense ICM-20948 IMU
QSPI flash memory|&nbsp;|4 MB

<br>

## Disclaimer

SoftRF firmware for Stylus Edition is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  

Author of SoftRF firmware:
- will reject any hardware related claims associated with LilyGO&#174; T-Impulse Plus product. Ask for support from seller or manufacturer ;
- reserves the right to suspend or terminate support of LilyGO&#174; T-Impulse Plus in the firmware at any time.

<!-- For the time being ( jul '26 ) there were **no** critical hardware issues reported for current version of the T-Impulse Plus product. However things my change over the time...<br> -->
If you have issues with bringing up your new LilyGO&#174; T-Impulse Plus or just not happy with the device - be prepared to execute your Purchase Protection plan.

<br>

## Bill of materials

### Required

Number|Part|Qty|Picture|Source
---|---|---|---|--- 
1|LilyGO&#174;<br>T-Impulse Plus&nbsp;<sup>3</sup>|1|![](https://cdn.shopify.com/s/files/1/0617/7190/7253/files/LILYGO-T-Impulse-Plus_3.jpg)|[Seeed&nbsp;Store](https://lilygo.cc/products/t-lmpulse-plus)


<sup>3</sup> - **868 MHz** variant is applicable for these world regions: **EU**, **RU**, **NZ**, **SA**, **IN** ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **915 MHz** - **US**, **CA**, **AU**, **IL**, **KR** ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **433 MHz** - **CN** .<br>
<br>
