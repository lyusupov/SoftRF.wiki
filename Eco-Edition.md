<img src="https://www.lilygo.cc/cdn/shop/files/LILYGO-LORA_2.jpg" width="600" height="600">

* [Compatibility](https://github.com/lyusupov/SoftRF/wiki/Eco-Edition#compatibility-1)
* [Use cases](https://github.com/lyusupov/SoftRF/wiki/Eco-Edition#use-cases)
* [Disclaimer](https://github.com/lyusupov/SoftRF/wiki/Eco-Edition#disclaimer)
* [Bill of materials](https://github.com/lyusupov/SoftRF/wiki/Eco-Edition#bill-of-materials)
    * [Required](https://github.com/lyusupov/SoftRF/wiki/Eco-Edition#required)
    * [Recommended](https://github.com/lyusupov/SoftRF/wiki/Eco-Edition#recommended)
* [Quick start](https://github.com/lyusupov/SoftRF/wiki/Eco-Edition#quick-start)
* [Settings](https://github.com/lyusupov/SoftRF/wiki/Eco-Edition#settings)

<br>

Word **Eco** in the name of this SoftRF Edition stands for
* Economy or
* Ecology

\- whatever you like more.

It is based on a small module that aims for a money saving at purchase time any applying less harm on the ecology when the device will be disposed at the end of it's life.

**ATTENTION** ! **Purpose of this SoftRF Edition is NOT for new users!** Instead, [Badge](https://github.com/lyusupov/SoftRF/wiki/Badge-Edition),
 [Prime Mk II](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkII), [Prime Mk III](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkIII) or [Dongle](https://github.com/lyusupov/SoftRF/wiki/Dongle-Edition) Editions are recommended for you to start with.<br>
**Eco Edition** is for those of **current** SoftRF users who already familiar with other devices and ready to spend own time and efforts to evaluate if the LilyGO T-Lora C6 module works appropriately for his or her needs.<br>
<br>
The **Eco** is based upon third-party's hardware - [**LilyGO T-Lora C6**](https://github.com/lyusupov/SoftRF/wiki/Eco-Edition#required) module, which is available for direct purchase from manufacturer at more or less reasonable price (18+ USD).<br>
<img src="https://cdn.shopify.com/s/files/1/0617/7190/7253/files/H725_08.jpg" width="600" height="600">

The **LilyGO T-Lora C6** module is an example of cutting edge technology. It contains:
* Espressif ESP32-C6 SoC ;
* Semtech SX1262 Long Range Low Power RF Transceiver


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

