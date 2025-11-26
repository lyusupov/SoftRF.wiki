![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Airventure-1.jpg)

<br>

* [Compatibility](https://github.com/lyusupov/SoftRF/wiki/Airventure-Edition#compatibility-3)
* [Airventure vs Handheld and Gizmo](https://github.com/lyusupov/SoftRF/wiki/Airventure-Edition#airventure-vs-handheld)
* [Screen pages](https://github.com/lyusupov/SoftRF/wiki/Airventure-Edition#screen-pages)
* [Disclaimer](https://github.com/lyusupov/SoftRF/wiki/Airventure-Edition#disclaimer)
* [Bill of materials](https://github.com/lyusupov/SoftRF/wiki/Airventure-Edition#bill-of-materials)
    * [Required](https://github.com/lyusupov/SoftRF/wiki/Airventure-Edition#required)
* [Quick start](https://github.com/lyusupov/SoftRF/wiki/Airventure-Edition#quick-start)
* [Settings](https://github.com/lyusupov/SoftRF/wiki/Airventure-Edition#settings)
* [Knob](https://github.com/lyusupov/SoftRF/wiki/Airventure-Edition#knob)
* [Buttons](https://github.com/lyusupov/SoftRF/wiki/Airventure-Edition#buttons)
* [GNSS switch](https://github.com/lyusupov/SoftRF/wiki/Airventure-Edition#gnss-switch)
* [LEDs](https://github.com/lyusupov/SoftRF/wiki/Airventure-Edition#leds)
* [Buzzer](https://github.com/lyusupov/SoftRF/wiki/Airventure-Edition#buzzer)
* [Battery life](https://github.com/lyusupov/SoftRF/wiki/Airventure-Edition#battery-life)
* [Display care](https://github.com/lyusupov/SoftRF/wiki/Airventure-Edition#display-care)
* [Optional equipment](https://github.com/lyusupov/SoftRF/wiki/Airventure-Edition#optional-equipment)
    * [SkyView](https://github.com/lyusupov/SoftRF/wiki/Airventure-Edition#skyview)
* [Links](https://github.com/lyusupov/SoftRF/wiki/Airventure-Edition#additional-information-on-thinknode-m5)

<br>

**Airventure Edition** is a variant of [SoftRF](https://github.com/lyusupov/SoftRF) DIY GA proximity awareness device been implemented in a small, lightweight product form factor.

The **Airventure** is a synergy of two leading edge technologies in one miniature unit:
1) [**SoftRF**](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkII) advanced radio, GNSS and air traffic processing core with data stream output, and
2) [**SkyView**](https://github.com/lyusupov/SoftRF/wiki/SkyView-EZ) air traffic visualization engine for an e-Paper display.  

It is supposed to require minimal skills from a user to begin with and gives an opportunity to evaluate if the SoftRF technology is appropriate for your needs.<br>
<br>
The **Airventure** is based on third-party's hardware - [**Elecrow&#174; ThinkNode M5**](https://github.com/lyusupov/SoftRF/wiki/Airventure-Edition#required) product, which is available for direct purchase from manufacturer at more or less reasonable price (50+ USD).<br>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://www.elecrow.com/media/wysiwyg/products/2025/ILM13205D/size_of_Thinknode_M5.jpg" width="600">


**ThinkNode M5** is:
* a multipurpose ,
* DIY-friendly ,
* low power ,
* lightweight

\- LoRaWAN GNSS assets tracker product.<br>
<br>
The **ThinkNode M5** is an example of cutting edge technology. It contains:
* Espressif ESP32-S3FN8 SoC ;
* Semtech SX1262 Long Range Low Power RF Transceiver ;
* Quectel L76K Low Power GNSS (GPS/GLONASS/BD) Receiver module ;
* GooDisplay® 1.54" SPI e-Paper display with backlight.

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Handheld-2.jpg)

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

## Airventure vs Handheld

This is a picture of [**Handheld**](https://github.com/lyusupov/SoftRF/wiki/Handheld-Edition), **Airventure** and [**Gizmo**](https://github.com/lyusupov/SoftRF/wiki/Gizmo-Edition) Editions, side by side.

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Airventure-4.jpg)

<br>
<br>

Edition|[Handheld](https://github.com/lyusupov/SoftRF/wiki/Handheld-Edition)&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg)|Airventure &nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg)|[Gizmo](https://github.com/lyusupov/SoftRF/wiki/Gizmo-Edition) &nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg)
---|---|---|---
First appearance|2025|2025|2025
Manufacturer|Elecrow|Elecrow|Elecrow
SoC|Nordic nRF52840|Espressif ESP32-S3|Espressif ESP32-S3
QSPI flash storage|2 MB||
sub-1GHz radio|Semtech SX1262|Semtech SX1262|Semtech SX1262
sub-1GHz antenna|external, RP-SMA|external, RP-SMA|external, PCB
Wi-Fi||2.4 GHz<br>802.11bgn|2.4 GHz<br>802.11bgn
Bluetooth|5 LE|5 LE|5 LE
Battery|Li-Ion 1200 mAh|Li-Ion 1200 mAh|Li-Ion 1000 mAh
GNSS receiver|HZM AT6558|HZM AT6558|
Display|1.54" e-Paper<br>with backlight|1.54" e-Paper<br>with backlight|1.3" OLED
USB|2.0 device|CH340K<br>USB to UART|CH340K<br>USB to UART
LED|red, blue|red, blue|red
Buzzer|1 pc|1 pc|1 pc
Certificates|[FCC&nbsp;CE](https://github.com/lyusupov/SoftRF/wiki/Handheld-Edition#certificates)|pending|

<br>

### Exterior

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Airventure-5.jpg)

<br>

### Interior

Both **Airventure** and [**Gizmo**](https://github.com/lyusupov/SoftRF/wiki/Gizmo-Edition) use the same Espressif ESP32-S3 SoC.<br>
[**Gizmo**](https://github.com/lyusupov/SoftRF/wiki/Gizmo-Edition) has a feature connector _( soldered separately )_ with 2.54 mm spacing. **Airventure** does not have this option.

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Airventure-6.jpg)

<br>

### Summary

**Airventure** has the same "look and feel" as [**Handheld Edition**](https://github.com/lyusupov/SoftRF/wiki/Handheld-Edition) does.<br>
However, it gives **Wi-Fi feature** that the [**Handheld**](https://github.com/lyusupov/SoftRF/wiki/Handheld-Edition) lacks of<br>
at cost of reduced [operating time from fully charged battery](https://github.com/lyusupov/SoftRF/wiki/Airventure-Edition#battery-life) and no storage space for aircrafts database.

<br>

## Screen pages

There are four different screens available:
* [Radar](https://github.com/lyusupov/SoftRF/wiki/Badge-Edition.-Screen-pages#radar)
* [Text](https://github.com/lyusupov/SoftRF/wiki/Badge-Edition.-Screen-pages#text)
* [Status](https://github.com/lyusupov/SoftRF/wiki/Badge-Edition.-Screen-pages#status)
* [UTC Clock](https://github.com/lyusupov/SoftRF/wiki/Badge-Edition.-Screen-pages#utc-clock)

You can use [Function button](https://github.com/lyusupov/SoftRF/wiki/Airventure-Edition#function-button) to switch between these screens.

The screens are better explained on [this page](https://github.com/lyusupov/SoftRF/wiki/Badge-Edition.-Screen-pages).

<br>

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Badge-5.jpg)|![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Badge-6.jpg)|![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Badge-8.jpg)|![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Badge-7.jpg)
:---:|:---:|:---:|:---:

<br>

## Disclaimer

SoftRF firmware for Airventure Edition is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  

In general a lot of Chinese DIY electronics manufacturers are known to behave this way:
* sometimes they may not apply necessary **Q.C.** before releasing of a product from factory ;
* they may arbitrary change schematics and electronic components from one batch to the next one.

Author of SoftRF firmware:
* will reject any hardware related claims associated with Elecrow&#174; ThinkNode M5 product. Ask for support from seller or manufacturer ;
* reserves the right to suspend or terminate support of Elecrow&#174; ThinkNode M5 in the firmware at any time.

For the time being ( Aug'25 ) there were **no** critical hardware issues reported for current version of the ThinkNode M5 product. However things my change over the time...<br>
If you have issues with bringing up your new Elecrow&#174; ThinkNode M5 or just not happy with the product - be prepared to execute your Purchase Protection plan.

## Bill of materials

### Required

Number|Part|Qty|Picture|Source
---|---|---|---|--- 
1|Elecrow&#174;<br>ThinkNode M5&nbsp;<sup>2</sup>|1|![](https://www.elecrow.com/media/catalog/product/cache/1917af0aa5ac872287906ce8b861b1aa/f/e/feature_of_thinknode_m5_1.jpg)|[Elecrow&nbsp;Store](https://www.elecrow.com/thinknode-m5-meshtastic-lora-signal-transceiver-esp32-s3-1-54-screen-gps-function.html)<br>[AliExpress](https://www.aliexpress.com/item/1005010302848822.html)

<sup>2</sup> - **868 MHz** variant is applicable for these world regions: **EU**, **RU**, **NZ**, **SA**, **IN** ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **915 MHz** - **US**, **CA**, **AU**, **KR**, **IL**.<br>

<br>
<br>

## Quick start

> [!TIP]  
> For the time being users of **Airventure Edition** should [build and install the SoftRF firmware](https://github.com/lyusupov/SoftRF/tree/master/software/firmware/source#esp32) by themselves.

<!--**Airventure Edition** is currently supported by recent [**Release 1.7.1**](https://github.com/lyusupov/SoftRF/releases/tag/1.7.1) ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg)  only.-->

1. Connect the **Airventure** device to a PC with bundled Type-C USB cable. Power it up by button press ;

2. Open up [**Meshtastic Flasher**](https://flasher.meshtastic.org) website in either **Chrome** or **Edge** browser ;

> [!IMPORTANT]  
> Once you install SoftRF over Meshtastic, please, be aware that further [SoftRF WebUI OTA firmware update method](https://github.com/lyusupov/SoftRF/wiki/Firmware-update-%28Web-method%29#esp32) may not work. Next time you'll decide to update the **Airventure** - you should use the Web Flasher method again.

<!-- 3. Download an appropriate version of SoftRF firmware from [this location](https://github.com/lyusupov/SoftRF/tree/master/software/firmware/binaries/ESP32S3/SoftRF/OTA) ; -->

3. Select `ThinkNode M5` target and custom firmware file as follows :

<img src="https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Airventure-2.jpg" width="800">

<br>
<br>

4. Complete the firmware installation procedure ;

<img src="https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Gizmo-5.jpg" width="800">

<br>

5. Move your **Airventure** into an area of good GPS/GLONASS/BeiDou/Galileo reception, turn on and leave nearby ;

6. Connect your Tablet/Cellphone to SoftRF Wi-Fi Access Point.<br> 
**SSID**: SoftRF-XXXXXX<br>
**Key**: 12345678<br>

7. Use a browser and proceed to this URL: _http://192.168.1.1_ ;

8. A page like this should come up:<br>

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Prime3-20.jpg)

<br>
<br>

## Settings

Access to Basic (radio) settings is provided over either Wi-Fi ( WebUI ) or Bluetooth.<br>
Description of Web UI settings is located [here](https://github.com/lyusupov/SoftRF/wiki/Settings).

> [!IMPORTANT]  
> Access to **Airventure** e-Paper UI settings is currently provided over **Bluetooth** or Serial interfaces only.<br>
> Make sure that [**Bluetooth feature is enabled**](https://github.com/lyusupov/SoftRF/wiki/Settings#built-in-bluetooth-10) in your device settings.<br>
> Please, use [**SoftRF Tool**](https://github.com/lyusupov/SoftRF/wiki/SoftRF-Configuration-Tool)&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg) or [**SoftRF Configurator**](https://github.com/egzumer/softrf_configurator)&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg) apps to alter the e-Paper UI settings.

[<img src="https://github.com/lyusupov/SoftRF/blob/master/documents/images/SoftRF_Tool-7.jpg" width="600" height="444">](https://github.com/lyusupov/SoftRF/wiki/SoftRF-Configuration-Tool)

<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/Airventure-3.jpg" width="600">

<br>
<br>

e-Paper UI settings description is located [there](https://github.com/lyusupov/SoftRF/wiki/SkyView-settings).

If you are an application developer and you think about to add the **Airventure** configuration menu into your software, please, use:
* [C/C++ header file](https://github.com/lyusupov/SoftRF/blob/master/software/app/interface/SoftRF.h) and
* [example of usage](https://github.com/lyusupov/SoftRF/blob/master/software/firmware/source/SkyWatch/NMEAHelper.cpp#L467) (in **SkyWatch**)

<br>

## Knob

The knob has two features:
1) it connects or disconnects battery terminal(s) to turn the device `On` or `Off`
2) it helps to adjust brightness of e-Paper display backlight

> [!IMPORTANT]  
> When you've turned the device `Off`  by the knob and then turn it `On` afterwards, please, be aware that:<br>
> 1. `Real Time Clock` (RTC) data will be cleared. UTC time will remain unset until very first positive GNSS fix<br>
> 2. expect to wait an extended time _(also known as **cold start** time)_ to get very first GNSS fix

<br>

## Buttons

<img src="https://github.com/user-attachments/assets/c7447e9c-2c0f-44e8-8726-244c20145d87" width="800">

<br>
<br>

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Handheld-6.jpg)

<br>

### Function button

When unit is in **Sleep**:<br>
- press and release Function button to turn the unit **On**.

<!--
> [!IMPORTANT]
> The button press may not wake the **Airventure** device up from sleep if the main battery is deeply discharged. It is recommended to charge it up for at least one hour by a USB charger, then retry.
-->

When unit is **On**:<br>
- press and release Function button to cycle between display view modes, or
- press and keep holding Function button for 2-3 seconds to put the unit into **Sleep**.

### Page button

- **Radar** view - cycle between zoom levels <br>
- **Text** view &nbsp;&nbsp; - cycle between aircraft info pages <br>

### Reset button

Press and release reset button one time to restart the SoftRF unit

## GNSS switch

The switch controls power supply for built-in GNSS receiver component.

> [!WARNING]  
> SoftRF firmware will not operate properly when the GNSS feature is turned OFF.<br>
> Please, make sure that the switch is in ON position all the time.

## LEDs

When unit is **On**:<br>

* steady red LED indicates unit power on status ;
* flashing red LED indicates low battery charge level.

When unit is **Off**:<br>

* red LED indicates charging status.

## Buzzer

The buzzer makes a four-tone sound at boot time to indicate completion of initialization sequence.<br>

It plays a short melody at very first GNSS fix. A positive GNSS fix is required to start transmitting of radio packets and to decode received ones properly.

When air traffic situation needs attention from a pilot - the **Airventure** makes one tone beep.

<br>

## Battery life

Current consumption from 3.7 Volt battery:

Mode|Average current
---|--- 
Active<br>Wi-Fi ON<br>backlight OFF|<p align="center">150 mA</p>
Active<br>Wi-Fi ON<br>backlight FULL|<p align="center">180 mA</p>
Sleep|<p align="center">0.5 mA</p> 
Off|<p align="center">0 mA</p> 

Operating time from a full charge depends on your actual battery capacity.

<br>

## Display care

For e-Paper display care recommendations, please, read [this page](https://github.com/lyusupov/SoftRF/wiki/Badge-Edition.-Display-care).

<br>

## Optional equipment

### SkyView

[**SkyView EZ**](https://github.com/lyusupov/SoftRF/wiki/SkyView-EZ) ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg) is a DIY companion device for **SoftRF Airventure Edition**.

<p>&nbsp;&nbsp;&nbsp;<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/skyview-29-holder.jpg" height="296" width="243"></p>

<br>

[**SkyView Pico**](https://github.com/lyusupov/SoftRF/wiki/SkyView-Pico)&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg)

<p>&nbsp;&nbsp;&nbsp;<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/skyview-46.jpg" height="347" width="243"></p>

<br>

## Additional information on ThinkNode M5

1. [Elecrow&#174; ThinkNode M5 Wiki](https://www.elecrow.com/wiki/ThinkNode_M5_Meshtastic_LoRa_Signal_Transceiver_ESP32-S3.html)
2. [User Manual](https://www.elecrow.com/download/product/ILM13205D/ThinkNode_M5_User_Manual.pdf)
3. [Elecrow&#174; M5 video on YouTube](https://www.youtube.com/watch?v=wJOFrCaI7P4)

