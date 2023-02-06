![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Prime3-4.jpg)

* [Compatibility](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkIII#compatibility-1)
* [Disclaimer](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkIII#disclaimer)
* [Bill of materials](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkIII#bill-of-materials)
* [Quick start](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkIII#quick-start)
* [Settings](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkIII#settings)
* [Optional equipment](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkIII#optional-equipment)

<br>

TBD

## Compatibility <sup>1</sup>
Type|Protocol|FLARM|OGN tracker|PilotAware|Skytraxx|SoftRF
---|---|---|---|---|---|---
Radio|FLARM AIR V6|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>|||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_yellow_32.png)</p>|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>
&nbsp;|<p align="center">OGNTP</p>||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>|||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>
&nbsp;|<p align="center">P3I</p>|||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>
&nbsp;|<p align="center">FANET+</p>||||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>
Data|FLARM NMEA|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>
&nbsp;|Garmin GDL90|||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>
&nbsp;|<p align="center">Dump1090 &nbsp;</p>|||||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>
<!-- &nbsp;|<p align="center">MAVLINK</p>|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>|||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p> -->

<sup>1</sup> - it is necessary for a reader to distinguish the difference between statement "**compatible**"
and statement "**fully compatible**".<br>
&nbsp;&nbsp;&nbsp;&nbsp; SoftRF implements only a reasonable minimum of the protocols specs.
No "bells and whistles" so far.

## Supreme vs Classic

This is a picture of the T-Beam **Classic** and T-Beam **Supreme**, side by side:

<br>

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Prime3-11.jpg)

## Disclaimer

SoftRF firmware for Prime Edition Mark III is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.

Author of SoftRF firmware:
- will reject any hardware related claims associated with TTGO T-Beam board. Ask for support from seller or manufacturer ;
- reserves the right to suspend or terminate support of TTGO T-Beam in the firmware at any time.

For the time being ( Feb '23 ) there were **no** critical hardware issues reported for current version of the T-Beam board. However things my change over the time...<br>
If you have issues with bringing up your new T-Beam or just not happy with the board - be prepared to execute your Purchase Protection plan.

## Bill of materials

Number|Part|Qty|Picture|Source
---|---|---|---|--- 
1|LilyGO T-Beam <sup>1</sup>&nbsp;<sup>2</sup>|1|TBD|TBD
2|Antenna <br>868 MHz <sup>1</sup>|1|![](https://github.com/lyusupov/SoftRF/blob/master/documents/images/bom/ant1.jpg)|[EBay](http://www.ebay.com/itm/868mhz-antenna-868-mhz-WHIP-ANTENNA-Ham-Radio-long-range-transceiver-RF-Solution-/262595176897)<br>[AliExpress 1](https://www.aliexpress.com/item/868MHz-whip-wireless-antenna-RF-Solution-antenna-SMA-Male-1pcs/32811207766.html)&nbsp;[2](https://www.aliexpress.com/item/Antenna-868-Mhz-3dbi-Rubber-antenna-with-SMA-Plug-straight-connector/1553321879.html)  
3| Samsung 18650 Li-Ion battery|1|![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/bom/samsung-18650.jpg)|Local  

<sup>1</sup> - **868 MHz** variant is applicable for these world regions: **EU**, **RU**, **NZ**, **SA**, **IN** ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **915 MHz** - **US**, **CA**, **AU**, **IL**, **KR** ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **433 MHz** - **CN** .<br>
<sup>2</sup> - avoid purchasing of **T-Beam** with pre-installed '_Meshtastic_' unless you want to [install the **SoftRF** firmware](https://github.com/lyusupov/SoftRF/blob/master/software/firmware/binaries/README.md#esp32-s3) by yourself<br>
<br>

## Quick start

Use [these instructions](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkII.-Quick-start) to start operating with your delivered **Prime MkIII** board.

## Settings

Description of Web UI settings is located [here](https://github.com/lyusupov/SoftRF/wiki/Settings).

## Components

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/Prime3-14.jpg)

## GNSS

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/Prime3-13.jpg)

## Buttons

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/Prime3-10.jpg)

### Power (PWR) button function

When unit is **Off**:<br>
- press, wait then release Power button to turn the unit **On**.

When unit is **On**:<br>
- press and release Power button to scroll onto next OLED information page, or
- press and keep holding Power button for 2-3 seconds to turn the unit **Off**.

## LEDs

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/Prime3-12.jpg)

User LED flashes when built-in GNSS module has proper satellites fix.<br>

## Optional equipment

[**SkyView EZ**](https://github.com/lyusupov/SoftRF/wiki/SkyView-EZ) ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg) is a DIY companion device for **SoftRF Prime Mark II**.

<p>&nbsp;&nbsp;&nbsp;<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/skyview-29-holder.jpg" height="296" width="243"></p>

<br>
