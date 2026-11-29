<img src="https://github.com/user-attachments/assets/7cc81eee-0940-497c-b4f2-1635fe507958" width="600">

<br>
<br>

* [Compatibility](https://github.com/lyusupov/SoftRF/wiki/Concorde-Edition#compatibility-3)
* [ADS-B Out remark](https://github.com/lyusupov/SoftRF/wiki/Concorde-Edition#ads-b-out-remark)
* [Display brightness](https://github.com/lyusupov/SoftRF/wiki/Concorde-Edition#display-brightness)
* [AMOLED vs TFT](https://github.com/lyusupov/SoftRF/wiki/Concorde-Edition#amoled-vs-tft)
* [Disclaimer](https://github.com/lyusupov/SoftRF/wiki/Concorde-Edition#disclaimer)
* [Bill of materials](https://github.com/lyusupov/SoftRF/wiki/Concorde-Edition#bill-of-materials)
    * [Required](https://github.com/lyusupov/SoftRF/wiki/Concorde-Edition#required)
    * [Recommended](https://github.com/lyusupov/SoftRF/wiki/Concorde-Edition#recommended)
    * [Optional](https://github.com/lyusupov/SoftRF/wiki/Concorde-Edition#optional)
* [Quick start](https://github.com/lyusupov/SoftRF/wiki/Concorde-Edition#quick-start)
* [Settings](https://github.com/lyusupov/SoftRF/wiki/Concorde-Edition#settings)
* [Screen pages](https://github.com/lyusupov/SoftRF/wiki/Concorde-Edition#screen-pages)
* [Touch screen](https://github.com/lyusupov/SoftRF/wiki/Concorde-Edition#touch-screen)
* [Buttons](https://github.com/lyusupov/SoftRF/wiki/Concorde-Edition#buttons)
* [Voice traffic alerts](https://github.com/lyusupov/SoftRF/wiki/Concorde-Edition#voice-traffic-alerts)
* [Aircrafts database](https://github.com/lyusupov/SoftRF/wiki/Concorde-Edition#aircrafts-database)
* [Ethernet](https://github.com/lyusupov/SoftRF/wiki/Concorde-Edition#ethernet)
* [Battery life](https://github.com/lyusupov/SoftRF/wiki/Concorde-Edition#battery-life)
* [ADS-B Troubleshooting](https://github.com/lyusupov/SoftRF/wiki/Concorde-Edition#ads-b-troubleshooting)
* [Links](https://github.com/lyusupov/SoftRF/wiki/Concorde-Edition#additional-information-on-t-display-p4)
<!--* [ADS-B receiver](https://github.com/lyusupov/SoftRF/wiki/Concorde-Edition#ads-b-receiver)&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg)-->

<br>

**Concorde Edition** is a variant of [SoftRF](https://github.com/lyusupov/SoftRF) DIY GA proximity awareness device been implemented in a smartphone-like form factor.

The **Concorde** is a synergy of two leading edge technologies in one portable unit:
1) [**SoftRF**](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkII) advanced radio, GNSS and air traffic processing core with data stream output, and
2) [**SkyView**](https://github.com/lyusupov/SoftRF/wiki/SkyView-EZ) air traffic visualization engine with voice alerts.  

It is supposed to require minimal skills from a user to begin with and gives an opportunity to evaluate if the SoftRF technology is appropriate for your needs.<br>
<br>
The **Concorde** is based on third-party's hardware - [**LilyGO&#174; T-Display P4**](https://github.com/lyusupov/SoftRF/wiki/Concorde-Edition#required) **LR2021 AMOLED** product, which is available for direct purchase from manufacturer at more or less reasonable price ( 100+ USD ).<br>
<img src="https://cdn.shopify.com/s/files/1/0617/7190/7253/files/T-Display_-P4-H753-1_1.jpg" width="600">

**LilyGO&#174; T-Display P4** uses the most recent and advanced Semtech [**LR2021**](https://www.semtech.com/products/wireless-rf/lora-plus/lr2021) ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg) multi-band radio on the market
* sub-1 GHz band
* 2.1 GHz [S-band](https://en.wikipedia.org/wiki/S_band) 
* 2.4 GHz ISM band
* OOK modem @ 2 MBPS - [**ADS-B ES @ 1090 MHz**](https://github.com/lyusupov/SoftRF/wiki/SoftRF-LoRa-module#ads-b)  ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg)
* FSK modem @ 1041 KBPS - **ADS-B UAT @ 978 MHz**  ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg)

<img width="300" src="https://github.com/user-attachments/assets/3c6ccbb3-f5c8-40d4-8d4f-97f254246318" />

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
&nbsp;|<p align="center">1090&nbsp;ES<br>ADS-B</p>|||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)<sup>2</sup></p>||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)<sup>2</sup></p>
&nbsp;|<p align="center">978&nbsp;UAT<br>ADS-B</p>|||||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)<sup>2</sup></p>
Data|FLARM NMEA|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>
&nbsp;|Garmin GDL90|||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>
&nbsp;|<p align="center">Dump1090 &nbsp;</p>|||||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>
<!-- &nbsp;|<p align="center">MAVLINK</p>|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>|||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p> -->

<sup>1</sup> - it is necessary for a reader to feel the difference between statement "**compatible**"
and statement "**fully compatible**".<br>
&nbsp;&nbsp;&nbsp;&nbsp; SoftRF implements only a reasonable minimum of the protocols specs.
No "bells and whistles" so far ;<br>
<sup>2</sup> - Reception of traffic 'downlink' frames only.
<!--<sup>2</sup> - Receive of traffic 'downlink' frames only. Companion [**ADS-B receiver**](https://github.com/lyusupov/SoftRF/wiki/Concorde-Edition#ads-b-receiver) device is required<br>-->

<br>

## ADS-B Out remark

No doubts that an amateur-built non-certified low-cost ADS-B transponder is possible.<br>
It was shown to public by our own "proof-of-concept" study for :
- 1090 ES (["ADSB-Out" GitHub project](https://github.com/lyusupov/ADSB-Out)) in 2017, and
- 978 UAT (["UAT-test-signal" GitHub project](https://github.com/lyusupov/UAT-test-signal)) in 2018 .

However, as a certified and instrument rated pilot with 20+ years of experience, in no way I will give a tool for every looser in the world, all he/she can afford is to spend 100+ USD for the **LilyGO&#174; T-Display P4 LR2021**, to abuse the ADS-B technology and compromise my own flight safety and flight safety of every other air law abiding pilot.

SoftRF firmware does intentionally exclude every possibilities to transmit anything on 1090 _( or 978 )_ MHz radio frequency.<br>
Any attempt to contribute the transmit feature into SoftRF from aside will be blocked at very early stage.

<br>

## Display brightness

The product specs say that

<img width="600" src="https://github.com/user-attachments/assets/3dae6ed5-c680-4056-855c-fb7c3fc9aff9" />

<br>
<br>

This display brightness value of 500 nits ( cd/m² ) is less than typical 1000+ nits of luminance necessary to counter against direct sun light.

If your use case requires strong resistance to the sun light - think about other SoftRF solutions, such as
* [**Badge Edition**](https://github.com/lyusupov/SoftRF/wiki/Badge-Edition)&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg) , [**Handheld**](https://github.com/lyusupov/SoftRF/wiki/Handheld-Edition)&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg) or [**Airventure**](https://github.com/lyusupov/SoftRF/wiki/Airventure-Edition)&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg)
* [**SkyView EZ**](https://github.com/lyusupov/SoftRF/wiki/SkyView-EZ)&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg) or [**SkyView Pico**](https://github.com/lyusupov/SoftRF/wiki/SkyView-Pico)

<br>

## AMOLED vs TFT

The SoftRF operates with both variants of  LilyGO&#174; T-Display P4 - AMOLED (left) and TFT (right).

![](https://github.com/user-attachments/assets/13f91147-709e-4176-990c-7b03d3a2ca2a)

<br>

TFT variant is a little bit less expensive than AMOLED one.<br>
However, an "eye" of frontal camera installed in the TFT variant gives some obstruction to visibility of data representation on the screen.<br>
TFT technology takes more (in average) of energy from battery source even when display picture is dark. AMOLED power consumptions depends heavily on how bright is a picture shown on the display at this particular moment.

<br>

## Disclaimer

SoftRF firmware for Concorde Edition is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  

In general a lot of Chinese DIY electronics manufacturers are known to behave this way:
* sometimes they may not apply necessary **Q.C.** before releasing of a product from factory ;
* they may arbitrary change schematics and electronic components from one batch to the next one.

Author of SoftRF firmware:
* will reject any hardware related claims associated with LilyGO&#174; T-Display P4 LR2021 AMOLED product. Ask for support from seller or manufacturer ;
* reserves the right to suspend or terminate support of LilyGO&#174; T-Display P4 LR2021 AMOLED in the firmware at any time.

For the time being ( Feb'26 ) there were **no** critical hardware issues reported for current version of the T-Display P4 product. However things my change over the time...<br>
If you have issues with bringing up your new LilyGO&#174; T-Display P4 LR2021 AMOLED or just not happy with the product - be prepared to execute your Purchase Protection plan.

<br>

## Bill of materials

### Required

Number|Part|Qty|Picture|Source
---|---|---|---|--- 
1|LilyGO&#174;<br>T-Display P4<br>**LR2021**<br>AMOLED&nbsp;<sup>3</sup>|1|![](https://cdn.shopify.com/s/files/1/0617/7190/7253/files/LILYGO-T-DISPLAY-P4-H753_2.jpg)|[LilyGO&nbsp;Store](https://lilygo.cc/products/t-display-p4)<br>[AliExpress](https://www.aliexpress.com/item/1005011923191044.html)

<sup>3</sup> - **868 MHz** variant is applicable for these world regions: **EU**, **RU**, **NZ**, **SA**, **IN** ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **915 MHz** - **US**, **CA**, **AU**, **KR**, **IL**.<br>

> [!IMPORTANT]  
> Make sure that you are ordering **LR2021** ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg) variant of LilyGO&#174; T-Display P4 device.<br>
> Earlier made **SX1262** variant uses previous Semtech radio which is not able to receive ADS-B @ 1090 MHz or UAT @ 978 MHz.

<br>

### Recommended

The following USB 2.0 to TTL UART serial converter and DuPont 4 pin 1 mm to 2.54 mm adapter cable are in use **to install or upgrade firmware** of the LilyGO&#174; T-Display P4 **network** (Wi-Fi and Bluetooth) **co-processor** ( Espressif **ESP32-C6** ).

<br>

Number|Part|Qty|Picture|Source
---|---|---|---|--- 
2|CP2102 USB 2.0 to TTL UART serial converter|1|![](https://github.com/lyusupov/SoftRF/blob/master/documents/images/bom/cp2102.jpg)|[AliExpress](https://s.click.aliexpress.com/e/_okiKpoe)
3|DuPont 4pin 1mm to 2.54mm adapter cable|1|![](https://github.com/lyusupov/SoftRF/blob/master/documents/images/bom/4ph1mm254mm.jpg)|[AliExpress](https://s.click.aliexpress.com/e/_DksASpH)

### Optional

Number|Part|Qty|Picture|Source
---|---|---|---|---
4|SMA female to MMCX male adapter|1|![](https://github.com/user-attachments/assets/a8e0803a-d0bf-4e94-a735-42c7c97c545d)|[AliExpress](https://www.aliexpress.com/item/1005003394135716.html)<br>
5|Antenna <br>868 MHz <sup>4</sup>|1|![](https://github.com/lyusupov/SoftRF/blob/master/documents/images/bom/ant1.jpg)|[EBay](http://www.ebay.com/itm/868mhz-antenna-868-mhz-WHIP-ANTENNA-Ham-Radio-long-range-transceiver-RF-Solution-/262595176897)<br>[AliExpress 1](https://www.aliexpress.com/item/868MHz-whip-wireless-antenna-RF-Solution-antenna-SMA-Male-1pcs/32811207766.html)&nbsp;[2](https://www.aliexpress.com/item/Antenna-868-Mhz-3dbi-Rubber-antenna-with-SMA-Plug-straight-connector/1553321879.html)
6|Antenna <br>1090 MHz|1|![](https://github.com/lyusupov/SoftRF/blob/master/documents/images/bom/ant1.jpg)|[AliExpress](https://www.aliexpress.com/item/1005010562378335.html)

<sup>4</sup> - **868 MHz** variant is applicable for these world regions: **EU**, **RU**, **NZ**, **SA**, **IN** ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **915 MHz** - **US**, **CA**, **AU**, **IL**, **KR** ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **433 MHz** - **CN** .<br>

<br>

## Quick start

<!--
> [!IMPORTANT]  
> **Concorde Edition** is currently supported by recent [**Release 1.9**](https://github.com/lyusupov/SoftRF/releases/tag/1.9) ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg)  only.-->

Use [these instructions](https://github.com/lyusupov/SoftRF/wiki/Concorde-Edition.-Quick-start) to start operating with your delivered **Concorde** device.

## Settings

Access to Basic (radio) settings is provided over either Wi-Fi ( WebUI ) or Bluetooth.<br>
Description of Web UI settings is located [here](https://github.com/lyusupov/SoftRF/wiki/Settings).

> [!IMPORTANT]  
> Access to **Concorde** AMOLED UI settings is currently provided over **Bluetooth** or Serial interfaces only.<br>
> Make sure that [**Bluetooth feature is enabled**](https://github.com/lyusupov/SoftRF/wiki/Settings#built-in-bluetooth-10) in your device settings.<br>
> Please, use [**SoftRF Tool**](https://github.com/lyusupov/SoftRF/wiki/SoftRF-Configuration-Tool)&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg) or [**SoftRF Configurator**](https://github.com/egzumer/softrf_configurator)&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg) apps to alter the AMOLED UI settings.

[<img src="https://github.com/lyusupov/SoftRF/blob/master/documents/images/SoftRF_Tool-7.jpg" width="600" height="444">](https://github.com/lyusupov/SoftRF/wiki/SoftRF-Configuration-Tool)

<img src="https://github.com/user-attachments/assets/21d0ee90-eed0-4a92-8acf-5285059ae2d4" width="600">

<br>
<br>

AMOLED UI settings description is located [there](https://github.com/lyusupov/SoftRF/wiki/SkyView-settings).

If you are an application developer and you think about to add the **Concorde** configuration menu into your software, please, use:
* [C/C++ header file](https://github.com/lyusupov/SoftRF/blob/master/software/app/interface/SoftRF.h) and
* [example of usage](https://github.com/lyusupov/SoftRF/blob/master/software/firmware/source/SkyWatch/NMEAHelper.cpp#L467) (in **SkyWatch**)

<br>

## Screen pages

You've been able to see a **Radar** screen layout on top of this Wiki page.

And this is how a **Status** page looks like.

<img src="https://github.com/user-attachments/assets/43461273-dd5b-4280-882b-e9e93bd265e2" width="400">

<br>
<br>
<br>

Power on self test

<img width="400" src="https://github.com/user-attachments/assets/99f3ad39-982b-41ec-861a-7f2691e83f28" />


<br>
<br>

## Touch screen

The SoftRF firmware provides very basic support for the **Concorde** display touch screen function.

Swipe to the left or to the right makes a change of active screen page.

<img width="428" src="https://github.com/user-attachments/assets/03e8bf73-fdba-43be-8c45-93677733d9c7" />

<br>
<br>

Swipe up or down makes a change of Radar Screen zoom level.

<img width="428" src="https://github.com/user-attachments/assets/5379e81d-0a0a-4898-93ee-2da32ac0d561" />

<br>

> [!IMPORTANT]  
> White colored area in the middle of the screen is not applicable for touch or release actions. Start and end of you touch gesture beyond the white area to get positive effect necessary.

<br>
<br>

## Buttons

Hardware buttons of the LilyGO&#174; T-Display P4 are reserved for system management purposes, such as
* device reset
* firmware upgrade

SoftRF firmware is able to sense activity of one button only. This button is marked as "**P4 B**".<br>
Short press of the button flips pages on the screen. Use long press to proceed into a sleep mode.

<br>

## Voice traffic alerts

**Concorde Edition** is able to make voice traffic alerts by use of built-in speaker.

The Voice Alert engine has been inherited from SoftRF [**SkyView**](https://github.com/lyusupov/SoftRF/wiki/SkyView-EZ)&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg).
If you own the **SkyView** already - there will be no surprises.

> [!TIP]
> 1. When there are few aircrafts around - the voice alert will be issued for a one that is considered to be the most dangerous ;
> 2. Air traffic flying further than 9 kilometers away is reported as **"9 km"** , air traffic flying higher or lower than 500 meters relative to your altitude is reported as **"500 m"**.

Speech synthesis is made with use of pre-recorded audio files located on a micro-SD card.

<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/bom/microSD.jpg" height="188" width="252">

<br>

Make sure that the card is empty and has been formatted properly.

1. Create **Audio** folder in root directory of your card ;

2. Download [this ZIP file](https://github.com/lyusupov/SoftRF/raw/master/software/data/Audio/google_speech_voices.zip) from [this location](https://github.com/lyusupov/SoftRF/tree/master/software/data/Audio) ;

3. Extract files from the ZIP archive into the **Audio** folder .

<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/skyview-15.JPG" height="420" width="600">

<br>
<br>

## Aircrafts database

The **Concorde Edition** is able to use a micro-SD card storage to operate with 'Aircrafts Database' ( [OGN DDB](http://wiki.glidernet.org/ddb) ):

<img width="400" src="https://github.com/user-attachments/assets/ad248012-9c06-4257-9f40-890ca2cecdb2" />

<br>
<br>

For details, please, read this [**Aircrafts database** page](https://github.com/lyusupov/SoftRF/wiki/Concorde-Edition.-Aircrafts-database).

<br>

<!--## ADS-B receiver

An RTL-SDR USB dongle is a companion device for **Concorde Edition** that helps to receive ADS-B traffic at 1090 MHz.

<img width="600" src="https://github.com/user-attachments/assets/05c34bb1-80f6-476a-a2a6-9356c9ab6577" />

<br>
<br>

WebUI of the **Concorde** has a status line dedicated to the RTL-SDR feature.

<img width="600" src="https://github.com/user-attachments/assets/dcfc5891-69e3-44fd-b6c8-0d936ceed603" />

<br>
<br>

> [!IMPORTANT]  
> 1. There is a USB Type-A port hardware design limitation of the LilyGO&#174; T-Display P4 Version 1.0 - the port can supply power to connected USB device only when an external 5 Volt input power is fed over Type-C connector ;
> 2. Hot plug of an RTL-SDR dongle is **not supported** at this time.

<br>-->

## Ethernet

Wired network port _( RJ-45 )_ is not supported at this time. Use wireless _( Wi-Fi or Bluetooth )_ connection instead.

<br>

## Battery life

Current consumption from 3.7 Volt battery:

Mode|AMOLED|TFT
---|---|---
Active<!--<br>Wi-Fi ON-->|<p align="center">270 mA</p>|<p align="center">380 mA</p>
Off|<p align="center">0 mA</p>|<p align="center">0 mA</p> 

Operating time from a full charge depends on your actual battery capacity.

<br>

## ADS-B Troubleshooting

One can access to **Concorde** "raw" ADS-B air traffic data by means of the WebUI.<br>
Open this URL up in a browser: http://192.168.1.1/modes

<br>
<img width="600" src="https://github.com/user-attachments/assets/4afc0fe1-25be-40a0-ba7e-a63998415079" />

<br>
<br>

## Additional information on T-Display P4

1. [LilyGO&#174; T-Display P4 on GitHub](https://github.com/Xinyuan-LilyGO/T-Display-P4)
2. [LilyGO&#174; T-Display P4 video on Facebook](https://www.facebook.com/watch/?v=1390437936617023)

