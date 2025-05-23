<img src="https://www.radiomasterrc.com/cdn/shop/files/05_b88ac8e6-7ce5-497f-96a9-2761cd12316f_1800x1800.jpg" width="600">

* [Compatibility](https://github.com/lyusupov/SoftRF/wiki/Nano-Edition#compatibility-3)
* [Nano vs UAV](https://github.com/lyusupov/SoftRF/wiki/Nano-Edition#nano-vs-uav)
* [Screen pages](https://github.com/lyusupov/SoftRF/wiki/Nano-Edition#screen-pages)
* [Disclaimer](https://github.com/lyusupov/SoftRF/wiki/Nano-Edition#disclaimer)
* [Bill of materials](https://github.com/lyusupov/SoftRF/wiki/Nano-Edition#bill-of-materials)
    * [Required](https://github.com/lyusupov/SoftRF/wiki/Nano-Edition#required)
* [Links](https://github.com/lyusupov/SoftRF/wiki/Nano-Edition#additional-information-on-radiomaster-xr1) 

<br>

**Nano Edition** is a successor of SoftRF [**UAV Edition**](https://github.com/lyusupov/SoftRF/wiki/UAV-Edition).

It is supposed to require minimal skills from a builder to begin with and gives an opportunity to evaluate if the SoftRF technology is appropriate for your needs.<br>
<br>
The **Nano** is based upon third-party's hardware - [**RadioMaster&#174; XR1**](https://github.com/lyusupov/SoftRF/wiki/Nano-Edition#required) product, which is available for direct purchase from manufacturer at more or less reasonable price (10+ USD).<br>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<img src="" width="600">
![](https://cdn.shopify.com/s/files/1/0609/8324/7079/files/10_d9fe5e8e-f698-4545-a665-3147b5065c8c_480x480.jpg)

<br>

The **RadioMaster&#174; XR1** is an example of cutting edge technology. It contains:
* Espressif ESP32-C3 SoC ;
* 4 MBytes of internal flash memory ;
* Semtech LR1121&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg) Long Range Low Power RF Transceiver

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

## Nano vs UAV

TBD

<br>

## Disclaimer

SoftRF firmware for Nano Edition is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  

In general a lot of Chinese DIY electronics manufacturers are known to behave this way:
* sometimes they may not apply necessary **Q.C.** before releasing of a product from factory ;
* they may arbitrary change schematics and electronic components from one batch to the next one.

Author of SoftRF firmware:
* will reject any hardware related claims associated with RadioMaster&#174; XR1 product. Ask for support from seller or manufacturer ;
* reserves the right to suspend or terminate support of RadioMaster&#174; XR1 in the firmware at any time.

For the time being ( June'25 ) there were **no** critical hardware issues reported for current version of the XR1 product. However things my change over the time...<br>
If you have issues with bringing up your new RadioMaster&#174; XR1 or just not happy with the board - be prepared to execute your Purchase Protection plan.

<br>

## Bill of materials

### Required

Number|Part|Qty|Picture|Source
---|---|---|---|--- 
1|RadioMaster&#174;<br>XR1&nbsp;<sup>2</sup>|1|![](https://www.radiomasterrc.com/cdn/shop/files/RP1-2.4_900_1800x1800.png)|[AliExpress 1](https://s.click.aliexpress.com/e/_oDLR2Xc)&nbsp;[2](https://www.aliexpress.com/item/1005008449852662.html)<br>[RadioMaster&nbsp;Store](https://www.radiomasterrc.com/products/xr1-nano-multi-frequency-expresslrs-receiver)<br>[Banggood](https://www.banggood.com/custlink/mDm8sKupjB?title=XR1)

<sup>2</sup> - **868 MHz** variant is applicable for these world regions: **EU**, **RU**, **NZ**, **SA**, **IN** ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **915 MHz** - **US**, **CA**, **AU**, **KR**, **IL**.<br>

<br>

## Additional information on RadioMaster XR1

1. [RadioMaster&#174; XR1 product page](https://www.radiomasterrc.com/products/xr1-nano-multi-frequency-expresslrs-receiver)
2. [Oscar Liang article](https://oscarliang.com/radiomaster-xr1-xr2-xr3-xr4-elrs-receivers/)
