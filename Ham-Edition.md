
![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/ham-23.jpg)

<br>

* [Use case](https://github.com/lyusupov/SoftRF/wiki/Ham-Edition#use-case)
* [Compatibility](https://github.com/lyusupov/SoftRF/wiki/Ham-Edition#compatibility-1)
* [Operating frequencies](https://github.com/lyusupov/SoftRF/wiki/Ham-Edition#operating-frequencies)
* [Legitimate use](https://github.com/lyusupov/SoftRF/wiki/Ham-Edition#legitimate-use)
* [Worldwide coverage](https://github.com/lyusupov/SoftRF/wiki/Ham-Edition#worldwide-coverage)
* [Tracking over Web](https://github.com/lyusupov/SoftRF/wiki/Ham-Edition#tracking-over-web)
* [Disclaimer](https://github.com/lyusupov/SoftRF/wiki/Ham-Edition#disclaimer)
* [Bill of materials](https://github.com/lyusupov/SoftRF/wiki/Ham-Edition#bill-of-materials)
    * [Required](https://github.com/lyusupov/SoftRF/wiki/Ham-Edition#required)
    * [Optional](https://github.com/lyusupov/SoftRF/wiki/Ham-Edition#optional)
* [Quick start](https://github.com/lyusupov/SoftRF/wiki/Ham-Edition#quick-start)
* [Settings](https://github.com/lyusupov/SoftRF/wiki/Ham-Edition#settings)
* [Antenna](https://github.com/lyusupov/SoftRF/wiki/Ham-Edition#antenna)
* [Buttons](https://github.com/lyusupov/SoftRF/wiki/Ham-Edition#buttons)
* [Screen pages](https://github.com/lyusupov/SoftRF/wiki/Ham-Edition#screen-pages)
* [GNSS receiver](https://github.com/lyusupov/SoftRF/wiki/Ham-Edition#gnss-receiver)
* [LEDs](https://github.com/lyusupov/SoftRF/wiki/Ham-Edition#leds)
* [Sensor](https://github.com/lyusupov/SoftRF/wiki/Ham-Edition#sensor)
* [Enclosure](https://github.com/lyusupov/SoftRF/wiki/Ham-Edition#enclosure)
* [APRS Ground Station](https://github.com/lyusupov/SoftRF/wiki/Ham-Edition#aprs-ground-station)
* [Useful links](https://github.com/lyusupov/SoftRF/wiki/Ham-Edition#additional-information-on-t-twr-plus-board) 
* [What's new in rev. 2.1 of TTGO T-TWR Plus](https://github.com/lyusupov/SoftRF/wiki/Ham-Edition#t-twr-plus-v21) ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg)

**Ham Edition** is a new member in family of [SoftRF devices](https://github.com/lyusupov/SoftRF#models). Unlike the other ones, **Ham** uses traditional [**APRS technology**](https://en.wikipedia.org/wiki/Automatic_Packet_Reporting_System) to report own position over _Ham Radio_ bands.

It is supposed to require minimal skills from a builder to begin with and gives an opportunity to evaluate if the SoftRF technology is appropriate for your needs.<br>

**Ham Edition** is based upon a partner's hardware - [**LilyGO&#174; T-TWR Plus**](https://github.com/lyusupov/SoftRF/wiki/Ham-Edition#bill-of-materials) (**T**wo-**W**ay **R**adio) board, which is available for direct purchase from manufacturer at more or less reasonable price.

<img src="https://www.lilygo.cc/cdn/shop/files/H709-T-TWRREV2_5.jpg" width="600">

![](https://cdn.shopify.com/s/files/1/0617/7190/7253/files/LILYGO-T-TWR-PLUS_5_96894f99-d87c-4b89-b286-a04413c0c9ba_600x600.jpg)

## Use case

Primary purpose of this SoftRF **Ham Edition** is to operate as an **APRS Beacon** in hands of aircraft pilots who are also qualified as **Licensed Amateur Radio Operators**.<br>
The time interval of position reports varies from 60 to 80 seconds _(the band fair use policy requirement)_. Be aware that, unlike other [SoftRF Editions](https://github.com/lyusupov/SoftRF#models), the **Ham** one is not designed for collision avoidance. It is best suited for:
* monitoring of your flight progress by Ground Support Team ;
* **S**earch **a**nd **R**escue operations.

## Compatibility <sup>1</sup>

Type|Protocol|FLARM|OGN tracker|PilotAware|Skytraxx|SoftRF
---|---|---|---|---|---|---
Radio|APRS|||||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>
Data|FLARM NMEA|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>
&nbsp;|Garmin GDL90|||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>
&nbsp;|<p align="center">Dump1090 &nbsp;</p>|||||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>
<!-- &nbsp;|<p align="center">MAVLINK</p>|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>|||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p> -->

<sup>1</sup> - it is necessary for a reader to distinguish the difference between statement "**compatible**"
and statement "**fully compatible**".<br>
&nbsp;&nbsp;&nbsp;&nbsp; SoftRF implements only a reasonable minimum of the protocols specs.
No "bells and whistles" so far.

## Operating frequencies

Region|VHF (MHz)|UHF (MHz)
---|---|---
Europe|144.8|432.5
Australia|145.175|439.1
New Zealand|144.575|432.575
US|144.39|445.925
China|144.64|
South Korea|144.62|

## Legitimate use

To operate a radio transmitting device on the frequencies listed above it is typically necessary to hold current and valid **Amateur Radio Operator License** issued by your local government or non-government authority.

## Worldwide coverage

This is an illustration of numerous active [APRS stations around the world](https://aprsdirect.de):

<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/ham-6.jpg" width="800">

## Tracking over Web

For best results with [**GliderNet**](http://wiki.glidernet.org) it is highly recommended to register your **Ham Edition** Device ID in the [**OGN DDB**](http://wiki.glidernet.org/ddb) at least one day prior to the first use.

### Glider Tracker

Website: https://glidertracker.org

![](https://user-images.githubusercontent.com/5849637/259740758-3892d4b3-800f-4ed4-b380-9d4974dabbee.png)

### Spot the gliders

Website: https://live.glidernet.org

<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/ham-18.jpg" width="800">

### Glider Radar

Website: https://www.gliderradar.com

<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/ham-5.jpg" width="800">

### APRS Map

Website: https://aprs-map.info , https://aprsdirect.de

![](https://user-images.githubusercontent.com/5849637/262591068-8b5dd933-5ed4-4784-b9ed-9a9bee918113.png)

## Disclaimer

SoftRF firmware for Ham Edition is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.

Author of SoftRF firmware:
- will reject any hardware related claims associated with LilyGO&#174; T-TWR Plus board. Ask for support from seller or manufacturer ;
- reserves the right to suspend or terminate support of LilyGO&#174; T-TWR Plus in the firmware at any time.

For the time being ( August '23 ) there were **no** critical hardware issues reported for current version of the T-TWR Plus board. However things my change over the time...<br>
If you have issues with bringing up your new T-TWR Plus or just not happy with the board - be prepared to execute your Purchase Protection plan.

## Bill of materials

### Required

Number|Part|Qty|Picture|Source
---|---|---|---|--- 
1|LilyGO&#174;<br>T-TWR Plus<br>V2.x&nbsp;<sup>2</sup>|1|![](https://ae04.alicdn.com/kf/S0ae308c50b514628a164761906b0ab2cr.jpg)|**V2.1**:![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg)<br>[AliExpress](https://s.click.aliexpress.com/e/_DFsx9Oj)<br>[LilyGO&nbsp;Store](https://www.lilygo.cc/products/t-twr-rev2-1)<br><br>**V2.0**:<br>[AliExpress 1](https://s.click.aliexpress.com/e/_DkHkWnD)&nbsp;[2](https://aliexpress.ru/item/1005005734253889.html)<br>[Banggood](https://www.banggood.com/custlink/mDGP9CmJos)<br>[LilyGO&nbsp;Store](https://www.lilygo.cc/products/t-twr-plus)<!--&nbsp;[2](https://s.click.aliexpress.com/e/_Dl9sUrF)&nbsp;[3](https://www.aliexpress.com/item/3256805511495839.html)<br>--><br>[Alibaba](https://www.alibaba.com/product-detail/LILYGO-T-TWR-Plus-ESP32-S3_1600812995773.html)
2|Samsung 21700 Li-Ion battery&nbsp;<sup>3</sup>|1|![](https://ir.ozone.ru/s3/multimedia-s/wc800/6238871080.jpg)|[AliExpress 1](https://s.click.aliexpress.com/e/_DmpH2z5)&nbsp;[2](https://www.aliexpress.com/item/1005005852959379.html)&nbsp;[3](https://www.aliexpress.com/item/1005005853075057.html)

<sup>2</sup> - **"Standard"** version of **T-TWR Plus** device is the only supported at this time. This version contains SA868 radio module with NiceRF factory default firmware ;<br>
<sup>3</sup> - battery is a mandatory component for T-TWR Plus **V2.1** built-in SA868 radio module to operate properly.<br>

<br>

### Optional

Number|Part|Qty|Picture|Source
---|---|---|---|---
3|Bosch BMP280 pressure sensor|1|![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/bom/bmp-280.jpg)|[AliExpress](http://s.click.aliexpress.com/e/Ole590MC)<br>
4|Diamond  A144-S5 Antenna|1|![](https://m.media-amazon.com/images/I/2115dEBtrpL._AC_.jpg)|[Amazon](https://www.amazon.com/Diamond-Antenna-Original-A144S5-Station/dp/B01GW6MRCY)<br>
<!--4|micro SD card|1|<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/bom/microSD.jpg" height="188" width="252">|[AliExpress](https://s.click.aliexpress.com/e/_DEFhJuh)-->

## Quick start

Use [these instructions](https://github.com/lyusupov/SoftRF/wiki/Ham-Edition.-Quick-start) to start operating with your delivered **Ham Edition** board.

<br>

<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/ham-21.jpg" width="600">

<br>

## Settings

Description of Web UI settings is located [here](https://github.com/lyusupov/SoftRF/wiki/Settings).

Few advanced settings _(beyond WebUI minimum)_ can be applied with **settings.json** file stored in the FAT filesystem of **Ham Edition's** emulated USB Mass Storage:

<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/ham-17.jpg" width="800">

<br>
<br>

Follow these steps to get access to the advanced settings for the first time:

1. Power on the **Ham Edition** and wait until completion of the boot sequence. Connect the device to a PC with USB cable ;

2. A pop-up message may come up to indicate that some disk needs to apply a certain format procedure. Confirm to format this 7.8 Mbytes storage with default FAT filesystem settings. Recommended volume name is **DATA** ;

3. Create **settings.json** file in root folder of the disk and edit the file similar to that shown on the picture above ;

4. Make safe disconnect of the **DATA** disk from the PC ;

5. Execute complete power off & power on cycle to apply these new settings for the **Ham** device.

<br>

**Ham Edition** specific JSON keywords are listed in this table:

1|2|3|4
---|---|---|---
class|SOFTRF|sa868|VHF
&nbsp; | &nbsp; | |UHF
 | | | |
&nbsp; | &nbsp; |fromcall|string value
 | | | |
&nbsp; | &nbsp; |tocall|string value
 | | | |
&nbsp; | &nbsp; |path|string value
 | | | |
&nbsp; | &nbsp; |dfreq|decimal integer value in Hz
 | | | |
&nbsp; | &nbsp; |vfreq|decimal integer value in Hz
 | | | |
&nbsp; | &nbsp; |sql|integer value in range 0-8
 | | | |
&nbsp; | &nbsp; |r22wa|false
&nbsp; | &nbsp; | |true

<br>

## Antenna

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/ham-11.jpg)

<br>

Band|SWR
---|:---:
**VHF**|![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/ham-13.jpg)
**UHF**|<img src="https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/ham-12.jpg" width="477">

<br>

## Buttons

### Power (PWR) button function

When unit is **Off**:<br>
- press, wait then release Power button to turn the unit **On**.

When unit is **On**:<br>
- press and release Power button to scroll onto next OLED information page, or
- press and keep holding Power button _(until the the OFF message will appear on the OLED)_ to turn the unit **Off**, then release the button.

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/Prime3-23.jpg)

<br>

To enforce power **Off** for the device at any time - press and keep holding the Power button for **more than 6 seconds**. This event will be handled directly at the T-TWR Plus hardware level _(AXP2101 PMU silicon)_. 

<br>

### BOOT button function

Button(s)|Function
---|---
BOOT with RESET|enter into Espressif Service Mode
BOOT short after RESET|enter into [bootloader](https://github.com/adafruit/tinyuf2/tree/master/ports/espressif) mode

<br>

### PTT button function

Developer's version of the [**SoftRF**](https://github.com/lyusupov/SoftRF) firmware for **Ham Edition** has basic support for the **Push-To-Talk** feature.<br>
It gives a chance to make an emergency NFM voice transmit and receive session on a **single user-defined 2m/70cm band frequency**. Even though this likely has little or no use for a certified pilot operating a separate air-band radio - it can make sense for other airspace users, such as para- and hang-gliding equipment operators, who may not be allowed to use radio bands assigned exclusively for manned civil air communications.<br>

<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/ham-22.jpg" width="400">

<br>
<br>

Built-in microphone is not the only audio source. To playback a pre-recorded weather/traffic/other advisory voice message _(**WAV** file)_ from a micro-SD card into air - press and hold **BOOT** button, then press the **PTT** one. 
This audio file name is **message.wav** and it has to be stored in **Audio** folder of the card. Recommended file format is: RIFF (little-endian) data, WAVE audio, Microsoft PCM, 16 bit, mono 11025 Hz. Playback of other formats may or may not work.
The file playback time should not exceed 30 seconds.

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/bom/microSD.jpg)

If the **PTT** feature testing will go smooth - it may become a part of a future [**Release**](https://github.com/lyusupov/SoftRF/releases).

<br>

## Screen pages

Even though the built-in OLED display is not bright enough to operate against direct sun light - it is still very useful as the system diagnostic tool.

There are two<!--four different--> screens available:
* [Radio](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkIII.-Screen-pages#radio)
* [Status](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkIII.-Screen-pages#status)
<!--* [Text](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkIII.-Screen-pages#text) <sup>2</sup>
* [Baro](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkIII.-Screen-pages#baro) <sup>3</sup>

<sup>2</sup> - 'Text' page is not available when the radio data receive function is disabled _( default setting )_ ;<br>
<sup>3</sup> - 'Baro' page is not available when the air pressure sensor is missing ;<br>-->

One can use **Power button** to switch between these screens.

The screens are better explained on [this page](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkIII.-Screen-pages).

<br>

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/ham-7.jpg)|![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/ham-8.jpg)|<!--![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Prime3-2.jpg)-->
:---:|:---:|:---:
<!--![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Prime3-7.jpg)||-->

<br>

## GNSS receiver

The LilyGO&#174; T-TWR Plus board comes with Quectel L76K GNSS module.

<img src="https://www.4gltemall.com/media/catalog/product/cache/1/image/650x650/9df78eab33525d08d6e5fb8d27136e95/q/u/quectel_l76k.jpg" width="400">

<br>

One may try [**this page**](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkIII.-GNSS-troubleshooting) out **to troubleshoot** the GNSS related issues if any.

<img src="https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Prime3-26.jpg" width="400">

<br>
<br>

## LEDs

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/ham-10.jpg)

Power LED|Status
---|---
ON|Supply power is ON and good
OFF|Supply power is OFF
Flashing|Low battery voltage <sup>4</sup>

**GNSS LED** flashes when the device has proper satellites fix.<br>

<sup>4</sup> - when battery charge level is almost "zero" - the system will indicate "**LOW BAT**" message on OLED display for a few seconds then will turn power off completely.

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/Prime3-29.jpg)

<br>

<br>

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/ham-9.jpg)

Radio LED|Status
---|---
Green|Receive is active
Red|Transmit is active
OFF|Radio is inactive

## Sensor

One can solder an external [I<sup>2</sup>C air pressure sensor](https://github.com/lyusupov/SoftRF/wiki/Ham-Edition#optional) as follows:

<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/ham-16.jpg" width="500"><br>


The sensor is to be detected at boot time:

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/ham-15.jpg)

<br>

One more OLED screen page is available when the sensor is active:

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Prime3-7.jpg)

<br>

## Enclosure

3D printed screw-less tool-less [**case for LILYGO T-TWR Plus Rev. 2.0**](https://github.com/OpenRTX/ttwrplus-case).&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg)

<br>

<img width="633" src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/ham-24.jpg">

<br>
<br>

<!--<img src="https://static.wixstatic.com/media/c9c394_8aeb5a786dcb40d1b58c441a330eb4a4~mv2.jpg/v1/fill/w_412,h_999,al_c,q_90/c9c394_8aeb5a786dcb40d1b58c441a330eb4a4~mv2.webp" width="300">-->
![](https://vr2xkp.org/wp-content/uploads/2023/12/t-twr_cover_thumb.jpg)

<br>

![](https://vr2xkp.org/wp-content/uploads/2023/12/t-case_thumb.jpg)

<br>

![](https://vr2xkp.org/wp-content/uploads/2023/12/t-case_l_thumb.jpg)

<br>

![](https://vr2xkp.org/wp-content/uploads/2023/12/t-case_r_thumb.jpg)

<br>
<br>

[**Enclosure for LILYGO T-TWR Plus Rev. 2.1**](https://www.printables.com/model/983103-lilygo-t-twr-v21-case)&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg)

<img src="https://media.printables.com/media/prints/983103/images/7503422_d3beece5-f576-42fd-af41-02450eb2492a_694eb4a8-a657-491a-940b-0fcc64c69ea1/thumbs/inside/1600x1200/jpg/1000047001.webp" width="800">

<br>

## APRS Ground Station

If you are going to operate your **Ham Edition** in an area of good APRS signal coverage - there is typically no need to setup a new APRS iGate equipment. However, someone may consider to deploy his (her) own APRS ground station for personal and public use.

For best results with [**GliderNet**](http://wiki.glidernet.org) it is highly recommended to use **aprs.glidernet.org** APRS-IS server instead of a default one.

### ESP32APRS

Features: &nbsp; APRS Internet Gateway + Digipeater + TNC<br>
Website : &nbsp; https://github.com/nakhonthai/ESP32APRS_T-TWR<br>
YouTube: &nbsp; [video 1](https://www.youtube.com/watch?v=juLlDPiNakw)&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg) , [2](https://www.youtube.com/watch?v=e9tvUChsF4U) , [3](https://www.youtube.com/shorts/TkRwaOvyXA8) , [4](https://www.youtube.com/shorts/Ue8LRRpVCSE)<br>
TikTok &nbsp;&nbsp; : &nbsp; [video 1](https://www.tiktok.com/@nakhontiktok/video/7297265199311015174)&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg)

<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/ham-19.jpg" width="800">

<br>
<br>

### Arctic Tracker on ESP32

Features: &nbsp; APRS Tracker , Digipeater and igate<br>
Website : &nbsp; https://github.com/Hamlabs/ArcticTracker-ESP32<br>

<!-- <img src="http://hamlabs.no/wp-content/uploads/sites/4/2023/01/Screenshot_20230110_223416.png" width="800"> -->
<img src="https://arctictracker-docs.readthedocs.io/en/latest/_images/webapp.2.png" width="800">

<br>
<br>

One can use a full size antenna with **Ground Station** to achieve the best range:

<br>

<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/ham-25.jpg" width="800">

<!--
### APRS-ESP

Features: &nbsp; AFSK1200 tracker , Digipeater , Internet Gateway , TNC<br>
Website : &nbsp; https://github.com/erstec/APRS-ESP ( successor of https://github.com/nakhonthai/ESP32IGate )<br>

<img src="https://user-images.githubusercontent.com/5849637/258585768-71c95a60-dc17-4e6e-a88b-036e8aba7c1a.png" width="800">

### PyPacket

Features: &nbsp; APRS Rx iGate framework for RTL-SDR devices<br>
Website : &nbsp; https://github.com/cceremuga/pypacket<br>

<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/ham-4.jpg" width="800">

### Ionosphere

Features: &nbsp; Receive, decode, log, upload [APRS](http://www.aprs.org/) packets using low cost [RTL-SDR](http://osmocom.org/projects/sdr/wiki/rtl-sdr) devices<br>
Website : &nbsp; https://github.com/cceremuga/ionosphere

<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/ham-3.jpg" width="800">
-->

<br>
<br>

### Dire Wolf

Features: &nbsp; **Dire Wolf** is a software AX.25 packet modem/TNC/RTL-SDR and APRS encoder/decoder.<br>
Website : &nbsp; https://github.com/wb2osz/direwolf

<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/ham-14.jpg" width="800">

<br>
<br>

## Additional information on T-TWR Plus board

1. LilyGO&#174; product
    * [info](https://www.lilygo.cc/products/t-twr-plus)
    * video [Rev. 2.0](https://video.aliexpress-media.com/play/u/ae_sg_item/2692476676/p/1/e/6/t/10301/1100172589030.mp4)&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg)&nbsp;[Rev. 2.1](https://twitter.com/lilygo9/status/1752865846727446786)&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg)
    * [GitHub](https://github.com/Xinyuan-LilyGO/T-TWR)
2. Schematics: [Rev. 2.0](https://github.com/Xinyuan-LilyGO/T-TWR/blob/master/schematic/T-TWR-Plus_Rev2.0.pdf)&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg)&nbsp;&nbsp;[Rev. 2.1](https://github.com/Xinyuan-LilyGO/T-TWR/blob/master/schematic/T-TWR-Plus_Rev2.1.pdf)&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg)
3. [NiceRF SA868 module product info](https://www.nicerf.com/item/2w-embedded-walkie-talkie-module-sa868)
4. [SA868 module internal schematic](https://github.com/OpenRTX/sa8x8-fw/files/12232818/SA868-open.pdf)&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg)
5. [**APRS** @ 144.8 MHz transmit and receive video](https://drive.google.com/file/d/18a2PpIE4KQ6lYPcmPZgXnCYFSRYEqKz-/view)&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg)
6. one more T-TWR Plus [**APRS** video on Facebook](https://www.facebook.com/groups/aprsth/posts/6370012186367283/)
7. **HAMTech** Radio reviews of the T-TWR Plus on YouTube: [**1**](https://www.youtube.com/watch?v=1_rv_bs_KZ4) , [**2**](https://www.youtube.com/watch?v=nyZr14YXjko)&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg)
8. [**OpenRTX** for T-TWR Plus](https://openrtx.org/#/hardware/ttwrplus)&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg)&nbsp;[Twitter](https://twitter.com/OpenRtx/status/1704954487184453848)&nbsp;,&nbsp;[nightly build](https://files.openrtx.org/nightly/)

<br>

## T-TWR Plus V2.1

All major improvements of T-TWR Plus V2.1 product over it's previous version are listed on [the LilyGO Github page](https://github.com/Xinyuan-LilyGO/T-TWR#there-are-the-following-differences-between-rev21-and-rev20).

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/ham-29.jpg)

<br>
<br>

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/ham-28.jpg)


