<!--<img src="https://www.elecrow.com/media/catalog/product/cache/1917af0aa5ac872287906ce8b861b1aa/f/e/feature_of_thinknode-m1_for_meshtastic_with_case.jpg" width="800">-->
![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Gizmo-1.jpg)


* [Compatibility](https://github.com/lyusupov/SoftRF/wiki/Gizmo-Edition#compatibility-1)
* [Gizmo vs Midi](https://github.com/lyusupov/SoftRF/wiki/Gizmo-Edition#gizmo-vs-midi)
* [Use cases](https://github.com/lyusupov/SoftRF/wiki/Gizmo-Edition#use-cases)
* [Disclaimer](https://github.com/lyusupov/SoftRF/wiki/Gizmo-Edition#disclaimer)
* [Bill of materials](https://github.com/lyusupov/SoftRF/wiki/Gizmo-Edition#bill-of-materials)
    * [Required](https://github.com/lyusupov/SoftRF/wiki/Gizmo-Edition#required)
    * [Recommended](https://github.com/lyusupov/SoftRF/wiki/Gizmo-Edition#recommended)
* [Quick start](https://github.com/lyusupov/SoftRF/wiki/Gizmo-Edition#quick-start)
* [Settings](https://github.com/lyusupov/SoftRF/wiki/Gizmo-Edition#settings)
* [Buttons](https://github.com/lyusupov/SoftRF/wiki/Gizmo-Edition#buttons)
* [Screen pages](https://github.com/lyusupov/SoftRF/wiki/Gizmo-Edition#screen-pages)
* [LED](https://github.com/lyusupov/SoftRF/wiki/Gizmo-Edition#led)
* [Buzzer](https://github.com/lyusupov/SoftRF/wiki/Gizmo-Edition#buzzer)
* [Wiring](https://github.com/lyusupov/SoftRF/wiki/Gizmo-Edition#wiring)
    * [GNSS](https://github.com/lyusupov/SoftRF/wiki/Gizmo-Edition#gnss)
    * [Sensor](https://github.com/lyusupov/SoftRF/wiki/Gizmo-Edition#sensor)
* [Battery life](https://github.com/lyusupov/SoftRF/wiki/Gizmo-Edition#battery-life)
* [Optional equipment](https://github.com/lyusupov/SoftRF/wiki/Gizmo-Edition#optional-equipment)
    * [SkyView](https://github.com/lyusupov/SoftRF/wiki/Gizmo-Edition#skyview)
* [Links](https://github.com/lyusupov/SoftRF/wiki/Gizmo-Edition#additional-information-on-thinknode-m2)

<br>

**Gizmo Edition** is a variant of [SoftRF](https://github.com/lyusupov/SoftRF) DIY GA proximity awareness device been implemented in a small, lightweight product form factor.

It is supposed to require minimal skills from a builder to begin with and gives an opportunity to evaluate if the SoftRF technology is appropriate for your needs.<br>
<br>
The **Gizmo** is based upon third-party's hardware - [**Elecrow&#174; ThinkNode M2**](https://github.com/lyusupov/SoftRF/wiki/Gizmo-Edition#required) product, which is available for direct purchase from manufacturer at more or less reasonable price (40+ USD).<br>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://www.elecrow.com/media/catalog/product/cache/1917af0aa5ac872287906ce8b861b1aa/s/i/size_of_thinknode-m2_for_meshtastic_with_case_1.jpg" width="600">


**ThinkNode M2** is:
* a multipurpose ,
* DIY-friendly ,
* low power ,
* lightweight

\- LoRaWAN GNSS assets tracker product.<br>
<br>
The **ThinkNode M2** is an example of cutting edge technology. It contains:
* Espressif ESP32-S3FN8 SoC ;
* Semtech SX1262 Long Range Low Power RF Transceiver ;
* 1.3" 128x64 I<sup>2</sup>C OLED display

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

<br>

## Gizmo vs Midi

This is a picture of [**Midi**](https://github.com/lyusupov/SoftRF/wiki/Midi-Edition) and **Gizmo** Editions, side by side.

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Gizmo-3.jpg)

<br>
<br>

Edition|[Midi](https://github.com/lyusupov/SoftRF/wiki/Midi-Edition)|Gizmo|
---|---|---
First appearance|2023|2025
Manufacturer|Heltec|Elecrow
SoC|Espressif ESP32-S3|Espressif ESP32-S3
Flash memory|8 MB|4 MB
sub-1GHz radio|SX1262|SX1262
Battery|ext. Li-Ion|**built-in** Li-Ion<br>1000 mAh
GNSS|**built-in** UC6580|ext. uBlox Neo-8
Display|built-in 0.96" TFT|built-in **1.3"** OLED
LED|2 pcs.|1 pc.
Buttons|BOOT<br>RESET|BOOT<br>RESET<br>POWER<br>FUNCTION
Buzzer||1 pc.
USB|2.0 FS<br>`Client/Host|CH340K<br>USB to UART
Air pressure sensor|ext. BMP280|ext. BMP280

<br>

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

For the time being ( May'25 ) there were **no** critical hardware issues reported for current version of the ThinkNode M2 product. However things my change over the time...<br>
If you have issues with bringing up your new Elecrow&#174; ThinkNode M2 or just not happy with the product - be prepared to execute your Purchase Protection plan.

## Bill of materials

### Required

Number|Part|Qty|Picture|Source
---|---|---|---|--- 
1|Elecrow&#174;<br>ThinkNode M2&nbsp;<sup>2</sup>|1|![](https://www.elecrow.com/media/catalog/product/cache/1917af0aa5ac872287906ce8b861b1aa/f/e/feature_of_thinknode-m1_for_meshtastic_with_case.jpg)|[AliExpress 1](https://s.click.aliexpress.com/e/_omLZWQ7)<br>[Elecrow&nbsp;Store](https://www.elecrow.com/thinknode-m2-meshtastic-lora-signal-transceiver-powered-by-esp32-s3-with-1-3-oled-display.html)
2|GNSS module|1|TBD|TBD

<sup>2</sup> - **868 MHz** variant is applicable for these world regions: **EU**, **RU**, **NZ**, **SA**, **IN** ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **915 MHz** - **US**, **CA**, **AU**, **KR**, **IL**.<br>

<br>

### Recommended

Number|Part|Qty|Picture|Source
---|---|---|---|---
3|SMA female to uFL adapter|1|![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/bom/SMA-IPEX.jpg)|[AliExpress](https://s.click.aliexpress.com/e/_AZ3TLT)<br>
4|868 MHz SMA dipole antenna&nbsp;<sup>3</sup>|1|![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/bom/ant_868_1.jpg)|[AliExpress](https://www.aliexpress.com/item/32811191641.html)
5|Antenna <br>868 MHz <sup>3</sup>|1|![](https://github.com/lyusupov/SoftRF/blob/master/documents/images/bom/ant1.jpg)|[EBay](http://www.ebay.com/itm/868mhz-antenna-868-mhz-WHIP-ANTENNA-Ham-Radio-long-range-transceiver-RF-Solution-/262595176897)<br>[AliExpress 1](https://www.aliexpress.com/item/868MHz-whip-wireless-antenna-RF-Solution-antenna-SMA-Male-1pcs/32811207766.html)&nbsp;[2](https://www.aliexpress.com/item/Antenna-868-Mhz-3dbi-Rubber-antenna-with-SMA-Plug-straight-connector/1553321879.html)
6|Bosch BMP280 pressure sensor|1|![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/bom/bmp-280.jpg)|[AliExpress](http://s.click.aliexpress.com/e/Ole590MC)<br>

<sup>3</sup> - **868 MHz** variant is applicable for these world regions: **EU**, **RU**, **NZ**, **SA**, **IN** ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **915 MHz** - **US**, **CA**, **AU**, **KR**, **IL**.<br>

<br>

## Quick start

> [!TIP]  
> **Gizmo Edition** is currently supported by recent [**Release 1.7.1**](https://github.com/lyusupov/SoftRF/releases/tag/1.7.1) ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg)  only.

<!--For the time being users of Gizmo Edition should [build and install the SoftRF firmware](https://github.com/lyusupov/SoftRF/tree/master/software/firmware/source#esp32) by themselves.-->

<br>

> [!IMPORTANT]  
> **Gizmo Edition** will not operate properly until you [**connect it to an external GNSS component**](https://github.com/lyusupov/SoftRF/wiki/Gizmo-Edition#gnss).

<br>

1. Connect the **Gizmo** device to a PC with bundled Type-C USB cable. Power it up by button press ;

2. Open up [**Meshtastic Flasher**](https://flasher.meshtastic.org) website in either **Chrome** or **Edge** browser ;

> [!IMPORTANT]  
> Once you install SoftRF over Meshtastic, please, be aware that further [SoftRF WebUI OTA firmware update method](https://github.com/lyusupov/SoftRF/wiki/Firmware-update-%28Web-method%29#esp32) may not work. Next time you'll decide to update the **Gizmo** - you should use the Web Flasher method again.

3. Download an appropriate version of SoftRF firmware from [this location](https://github.com/lyusupov/SoftRF/tree/master/software/firmware/binaries/ESP32S3/SoftRF/OTA) ;

4. Select `ThinkNode M2` target and custom firmware file as follows :

<img src="https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Gizmo-4.jpg" width="800">

<br>
<br>

5. Complete the firmware installation procedure ;

<img src="https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Gizmo-5.jpg" width="800">

<br>

6. Move your **Gizmo** into an area of good GPS/GLONASS/BeiDou/Galileo reception, turn on and leave nearby ;

7. Connect your Tablet/Cellphone to SoftRF Wi-Fi Access Point.<br> 
**SSID**: SoftRF-XXXXXX<br>
**Key**: 12345678<br>

8. Use a browser and proceed to this URL: _http://192.168.1.1_ ;

9. A page like this should come up:<br>

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Prime3-20.jpg)

<br>
<br>


## Settings

Description of Web UI settings is located [here](https://github.com/lyusupov/SoftRF/wiki/Settings).

<br>

## Buttons

<img src="https://www.elecrow.com/media/catalog/product/cache/1917af0aa5ac872287906ce8b861b1aa/h/a/hardware_overview_of_thinknode-m2_with_case.jpg" width="800">

<br>
<br>

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Gizmo-2.jpg)

<br>

### Power button

When unit is **Off**:<br>
- press, hold then release Power button to turn the unit **On**.

<!--
> [!IMPORTANT]
> The button press may not wake the **Gizmo** device up from sleep if the main battery is deeply discharged. It is recommended to charge it up for at least one hour by a USB charger, then retry.
-->

When unit is **On**:<br>
- press and release Power button to scroll onto next OLED information page, or
- press and keep holding Power button _(until the the OFF message will appear on the OLED)_ to turn the unit **Off**, then release the button.

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/Prime3-23.jpg)

<br>

To enforce power **Off** for the device at any time - press and keep holding the Power button for **more than 6 seconds**. This event will be handled directly at the ThinkNode M2 hardware level. 

<br>

### Function button

- **Text** view &nbsp;&nbsp; - cycle between aircraft info pages <sup>4</sup> <br>

<sup>4</sup> - applicable when more than one aircraft is received

<br>

### Reset button

- press and release reset button one time to restart the SoftRF unit

<br>

## Screen pages

Even though the built-in OLED display is not bright enough to operate against direct sun light - it is still very useful as the system diagnostic tool.

There are three different screens available:
* [Radio](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkIII.-Screen-pages#radio)
* [Status](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkIII.-Screen-pages#status)
* [Text](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkIII.-Screen-pages#text)

One can use [Power button](https://github.com/lyusupov/SoftRF/wiki/Gizmo-Edition#power-button) to switch between these screens.

The screens are better explained on [this page](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkIII.-Screen-pages).

<br>

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Prime3-5.jpg)|![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Prime3-6.jpg)|![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Prime3-2.jpg)
:---:|:---:|:---:

<br>

## LED

When unit is **On**:<br>

* steady red LED indicates unit power on status ;
* flashing red LED indicates low battery charge level.

When unit is **Off**:<br>

* red LED indicates charging status. It flashes when charging is in progress. It goes steady when charging is complete.

## Buzzer

The buzzer makes a four-tone sound at boot time to indicate completion of initialization sequence.<br>

It plays a short melody at very first GNSS fix. A positive GNSS fix is required to start transmitting of radio packets and to decode received ones properly.

When air traffic situation needs attention from a pilot - the **Gizmo** makes one tone beep.

<br>

## Wiring

### GNSS

ThinkNode M2|GNSS
---|---
GND|<p align="center">GND</p>
3V3|<p align="center">VCC</p>
IO 41|<p align="center">RXD</p>
IO 40|<p align="center">TXD</p>
IO 39|<p align="center">PPS</p>

**Signal levels**: 3.3 Volt<br>
**Transfer settings**: 9600 bps, 8N1<br>

### Sensor

ThinkNode M2|BMP280
---|--- 
3V3|<p align="center">VCC</p>
GND|<p align="center">GND</p>
IO 18|<p align="center">SCL</p> 
IO 8|<p align="center">SDA</p> 

> [!WARNING]  
> Reported pressure altitude value may deviate from true value at any time.

<br>

## Battery life

Current consumption from 3.7 Volt battery:

Mode|Average current
---|--- 
Active<br>GNSS is NC|<p align="center">90 mA</p>
Off|<p align="center">0.005 mA</p> 

Operating time from a full charge depends on your actual battery capacity.

When battery charge level is getting low - the [**red LED**](https://github.com/lyusupov/SoftRF/wiki/Gizmo-Edition#led) will start flashing to indicate that charging is necessary.<br>
When battery charge level is almost "zero" - the system will indicate "**LOW BAT**" message on OLED display for a few seconds then will turn power off completely.

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/Prime3-29.jpg)

<br>

## Optional equipment

### SkyView

[**SkyView EZ**](https://github.com/lyusupov/SoftRF/wiki/SkyView-EZ) ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg) is a DIY companion device for **SoftRF Gizmo Edition**.

<p>&nbsp;&nbsp;&nbsp;<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/skyview-29-holder.jpg" height="296" width="243"></p>

<br>

[**SkyView Pico**](https://github.com/lyusupov/SoftRF/wiki/SkyView-Pico)&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg)

<p>&nbsp;&nbsp;&nbsp;<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/skyview-46.jpg" height="347" width="243"></p>

<br>

## Additional information on ThinkNode M2

1. [Elecrow&#174; ThinkNode M2 Wiki](https://www.elecrow.com/wiki/ThinkNode-M2_Transceiver_Device%28Meshtastic%29_Power_By_NRF52840.html)
2. [User Manual](https://www.elecrow.com/download/product/CIL13002M/ThinkNode-M2_User_Manual.pdf)
3. [Datasheet](https://www.elecrow.com/download/product/CIL13002M/ThinkNode_M2_Meshtastic_Signal_Transceiver_DataSheet.pdf)
4. [Elecrow&#174; ThinkNode M2 on GitHub](https://github.com/Elecrow-RD/ThinkNode-M2-Meshtastic-LoRa-Signal-Transceiver-Powered-By-ESP32-S3-with-1.3-OLED-Display)
5. Articles:
    * [CNX Software](https://www.cnx-software.com/2025/05/11/thinknode-m2-esp32-s3-meshtastic-handset-features-1-3-inch-oled-display-1000-mah-battery/)
    * [Hackster](https://www.hackster.io/news/elecrow-s-thinknode-m2-is-a-lower-cost-successor-to-its-original-meshtastic-handheld-28bfed5b61fb)
6. [Unboxing Elecrow ThinkNode M1 & M2 video](https://www.youtube.com/watch?v=dA7PuCYg9oc)
