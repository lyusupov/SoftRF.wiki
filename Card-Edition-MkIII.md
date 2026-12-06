<!--[](https://files.seeedstudio.com/wiki/SenseCAP/MeshTrackerX1/X1First.png)-->
<!--<img width="540" src="https://github.com/user-attachments/assets/507117cb-0dff-4f2d-99fa-6a10f7c6d225" />-->
<!--<img width="600" src="https://i.imgur.com/qnjRIPD.jpeg" />-->
![](https://github.com/lyusupov/SoftRF/blob/master/documents/images/Card3-1.jpg)

<br>

* [Compatibility](https://github.com/lyusupov/SoftRF/wiki/Card-Edition-MkIII#compatibility-1)
* [ADS-B Out remark](https://github.com/lyusupov/SoftRF/wiki/Card-Edition-MkIII#ads-b-out-remark)
* [Certificates](https://github.com/lyusupov/SoftRF/wiki/Card-Edition-MkIII#certificates)
* [Card Mark III vs Card](https://github.com/lyusupov/SoftRF/wiki/Card-Edition-MkIII#card-mark-iii-vs-card)
* [Disclaimer](https://github.com/lyusupov/SoftRF/wiki/Card-Edition-MkIII#disclaimer)
* [Bill of materials](https://github.com/lyusupov/SoftRF/wiki/Card-Edition-MkIII#bill-of-materials)
* [Quick start](https://github.com/lyusupov/SoftRF/wiki/Card-Edition-MkIII#quick-start)
* [Settings](https://github.com/lyusupov/SoftRF/wiki/Card-Edition-MkIII#settings)
* [LEDs](https://github.com/lyusupov/SoftRF/wiki/Card-Edition-MkIII#leds)
* [Buzzer](https://github.com/lyusupov/SoftRF/wiki/Card-Edition-MkIII#buzzer)
* [Button](https://github.com/lyusupov/SoftRF/wiki/Card-Edition-MkIII#button)
* [Bluetooth LE](https://github.com/lyusupov/SoftRF/wiki/Card-Edition-MkIII#bluetooth-le)
* [ADS-B receive example](https://github.com/lyusupov/SoftRF/wiki/Card-Edition-MkIII#ads-b-receive-example)&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg)
* [UAT receive example](https://github.com/lyusupov/SoftRF/wiki/Card-Edition-MkIII#uat-receive-example)&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg)
* [Air pressure sensor](https://github.com/lyusupov/SoftRF/wiki/Card-Edition-MkIII#air-pressure-sensor)
* [Device Id](https://github.com/lyusupov/SoftRF/wiki/Card-Edition-MkIII#device-id)
* [Battery life](https://github.com/lyusupov/SoftRF/wiki/Card-Edition-MkIII#battery-life)
    * [Charging](https://github.com/lyusupov/SoftRF/wiki/Card-Edition-MkIII#charging)
* [Optional equipment](https://github.com/lyusupov/SoftRF/wiki/Card-Edition-MkIII#optional-equipment)
    * [SkyView](https://github.com/lyusupov/SoftRF/wiki/Card-Edition-MkIII#skyview)
    * [WebTop](https://github.com/lyusupov/SoftRF/wiki/Card-Edition-MkIII#webtop)
* [Use of multiple SoftRF units](https://github.com/lyusupov/SoftRF/wiki/Card-Edition-MkIII#use-of-multiple-softrf-units)
* [Useful links](https://github.com/lyusupov/SoftRF/wiki/Card-Edition-MkIII#additional-information-on-meshtracker-x1)
* [Troubleshooting](https://github.com/lyusupov/SoftRF/wiki/Card-Edition-MkIII#troubleshooting)

<br>

**Card Edition Mark III** is a direct successor of SoftRF [**Card Edition**](https://github.com/lyusupov/SoftRF/wiki/Card-Edition)&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg).

It is supposed to require minimal skills from a builder to begin with and gives an opportunity to evaluate if the SoftRF technology is appropriate for your needs.<br>

**Card Edition Mark III** is based on third-party's hardware - [**Seeed SenseCAP MeshTracker X1**](https://github.com/lyusupov/SoftRF/wiki/Card-Edition-MkIII#bill-of-materials) product, which is available for direct purchase from manufacturer at more or less reasonable price ( 40+ USD ).

<img width="800" src="https://github.com/user-attachments/assets/be6f471a-1dc9-428b-84e3-a81b67e528ff" />

**Seeed&#174; MeshTracker X1** uses the most recent and advanced Semtech [**LR2021**](https://www.semtech.com/products/wireless-rf/lora-plus/lr2021) ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg) multi-band radio on the market
* sub-1 GHz band
* 2.1 GHz [S-band](https://en.wikipedia.org/wiki/S_band) 
* 2.4 GHz ISM band
* OOK modem @ 2 MBPS - [**ADS-B ES @ 1090 MHz**](https://github.com/lyusupov/SoftRF/wiki/Card-Edition-MkIII#ads-b-receive-example)  ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg)
* FSK modem @ 1041 KBPS - [**ADS-B UAT @ 978 MHz**](https://github.com/lyusupov/SoftRF/wiki/Card-Edition-MkIII#uat-receive-example)  ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg)

<img width="300" src="https://github.com/user-attachments/assets/3c6ccbb3-f5c8-40d4-8d4f-97f254246318" />

## Compatibility <sup>1</sup>

Type|Protocol|FLARM|OGN tracker|PilotAware|Skytraxx|SoftRF
---|---|---|---|---|---|---
Radio|FLARM AIR V7|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>|||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_yellow_32.png)</p>|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>
&nbsp;|<p align="center">OGNTP</p>||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>|||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>
&nbsp;|<p align="center">P3I</p>|||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>
&nbsp;|<p align="center">FANET+</p>||||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>
&nbsp;|<p align="center">1090&nbsp;ES<br>ADS-B</p>|||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)<sup>2</sup></p>||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)<sup>2</sup></p>
&nbsp;|<p align="center">978&nbsp;UAT<br>ADS-B</p>|||||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)<sup>2</sup></p>
&nbsp;|<p align="center">SRD&nbsp;860<br>ADS-L</p>||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_yellow_32.png)</p>|||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_yellow_32.png)</p>
Data|FLARM NMEA|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>
&nbsp;|Garmin GDL90|||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>
&nbsp;|<p align="center">Dump1090 &nbsp;</p>|||||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>
<!-- &nbsp;|<p align="center">MAVLINK</p>|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>|||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p> -->

<sup>1</sup> - it is necessary for a reader to feel the difference between statement "**compatible**"
and statement "**fully compatible**".<br>
&nbsp;&nbsp;&nbsp;&nbsp; SoftRF implements only a reasonable minimum of the protocols specs.
No "bells and whistles" so far.<br>
<sup>2</sup> - Reception of traffic 'downlink' frames only.

<!--
> [!IMPORTANT]
> For the time being, in order to use **UAT** @ 978 MHz receive feature - one should [**build and install the SoftRF firmware binary**](https://github.com/lyusupov/SoftRF/tree/master/software/firmware/source#nrf52840) by him/herself.<br>
-->

<br>

## ADS-B Out remark

No doubts that an amateur-built non-certified low-cost ADS-B transponder is possible.<br>
It was shown to public by our own "proof-of-concept" study for :
- 1090 ES (["ADSB-Out" GitHub project](https://github.com/lyusupov/ADSB-Out)) in 2017, and
- 978 UAT (["UAT-test-signal" GitHub project](https://github.com/lyusupov/UAT-test-signal)) in 2018 .

However, as a certified and instrument rated pilot with 20+ years of experience, in no way I will give a tool for every looser in the world, all he/she can afford is to spend 40+ USD for the **Seeed&#174; MeshTracker X1**, to abuse the ADS-B technology and compromise my own flight safety and flight safety of every other air law abiding pilot.

SoftRF firmware does intentionally exclude every possibilities to transmit anything on 1090 _( or 978 )_ MHz radio frequency.<br>
Any attempt to contribute the transmit feature into SoftRF from aside will be blocked at very early stage.

<br>

## Certificates

**Seeed&#174; MeshTracker X1** has the following certificates of compliance :

* (EU) CE : VERIFICATION OF CONFORMITY<!--](https://files.seeedstudio.com/Seeed_Certificate/documents_certificate/114993369-CE.pdf)-->
* (US) FCC ID : [Z4T-TRACKER-X1](https://fcc.report/FCC-ID/Z4T-TRACKER-X1)

<img width="500" src="https://media-cdn.seeedstudio.com/media/catalog/product/cache/bb49d3ec4ee05b6f018e93f896b8a25d/4/-/4-100093876-sensecap-meshtracker-x1-for-meshtastic.jpg" />

It means that this device is approved by corresponding agencies for:
- land use and
- with genuine factory firmware.

<br>

## Card Mark III vs Card 


This is a <!--<sub>_( reposted )_</sub>--> picture of [**Card Classic**](https://github.com/lyusupov/SoftRF/wiki/Card-Edition) &nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg) _( left )_ and **Card Mk.III**&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg)  _( right )_ Editions, side by side.

<!--<img width="700" src="https://github.com/user-attachments/assets/2b8fd929-ed6c-445a-a305-84161d7ba1c5" />-->
![](https://github.com/lyusupov/SoftRF/blob/master/documents/images/Card3-2.jpg)

<br>

Edition|[Card](https://github.com/lyusupov/SoftRF/wiki/Card-Edition)&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg)|Card Mk III&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg)
---|---|---
First appearance|2024|2026
Manufacturer|Seeed Studio|Seeed Studio
SoC|Nordic nRF52840|Nordic nRF52840
QSPI flash memory|_not specified_ <sup>3</sup>|8 MB
sub-1GHz radio|Semtech LR1110|Semtech **LR2021**&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg)
sub-1GHz antenna|internal, PCB|internal, PCB
Battery|Li-Ion 700 mAh|Li-Ion **1100** mAh
GNSS receiver|Airoha AG3335|Airoha AG3335
GNSS band(s)|L1|L1&nbsp;+&nbsp;**L5**&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg)
USB|magnet clip<br>2.0 device|Type-C<br>2.0 device
LED|green|red<br>green<br>blue
Button(s)|1 pc.|1 pc.
Buzzer|1 pc.|1 pc.
Haptic||1 pc.
Sensors|QMA6100P accelerometer<br>light<br>temperature|**air pressure SPA06-003**&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg)<br>_optional_ STM LSM6D IMU<br>_optional_ Bosch BMM350 magnetometer
Water and dust<br>resistance|[IP65](https://en.wikipedia.org/wiki/IP_code)|[IP66](https://en.wikipedia.org/wiki/IP_code)
Certificates|[FCC](https://fcc.report/FCC-ID/Z4T-T1000-E)&nbsp;&nbsp;[CE](https://files.seeedstudio.com/Seeed_Certificate/documents_certificate/114993369-CE.pdf)|[FCC&nbsp;CE](https://github.com/lyusupov/SoftRF/wiki/Card-Edition-MkIII#certificates)
Weight (g)|32|45
Thickness (mm)|6.5|8

<sup>3</sup> - QSPI flash memory is not reported in the Seeed T1000-E specs. However, some of the hardware revisions [may (or may not) have this feature](https://github.com/Seeed-Studio/Adafruit_nRF52_Arduino/blob/1.1.10/variants/Seeed_Tracker_T1000_E_LoRaWAN/variant.h#L69-L80) available ;<br>

<br>

### Summary

New **Card Edition Mark III** ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg)
* can **receive ADS-B** ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg) air traffic @ 1090 MHz or
* can **receive UAT** ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg) air traffic @ 978 MHz
* able to **receive L5** band from GNSS constellations
* has **1.5 times** more of **battery capacity** than Classic Card does
* built-in **air pressure sensor** ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg) and vibration motor
* standard USB Type-C connector
* more of LED colors

<br>

> [!TIP]
> For numerous happy users of SoftRF [**Card Edition**](https://github.com/lyusupov/SoftRF/wiki/Card-Edition) there is [**a scenario**](https://github.com/lyusupov/SoftRF/wiki/Card-Edition-MkIII#use-of-multiple-softrf-units)&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg)<br>
> to continue operate this device in the same way as before <br>
> while dedicating [**Card Mark III**](https://github.com/lyusupov/SoftRF/wiki/Card-Edition-MkIII)&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg) for the purpose of **ADS-B**&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg) or **UAT**&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg) receive, when necessary.

<br>

## Disclaimer

Source code of SoftRF firmware for Card Edition Mark III is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.

Author of SoftRF firmware:
- will reject any hardware related claims associated with Seeed SenseCAP MeshTracker X1. Ask for support from seller or manufacturer ;
- reserves the right to suspend or terminate support of the MeshTracker X1 device in the firmware at any time.

For the time being ( Jul '26 ) there were **no** critical hardware issues reported for current version of the SenseCAP MeshTracker X1. However things my change over the time...<br>
If you have issues with bringing up your new MeshTracker X1 or just not happy with the device - be prepared to execute your Purchase Protection plan.

<br>

## Bill of materials

Number|Part|Qty|Picture|Source
---|---|---|---|--- 
1|Seeed<br>SenseCAP<br>**MeshTracker X1**|1|![](https://github.com/lyusupov/SoftRF/blob/master/documents/images/Card3-3.jpg)<!--![](https://i.imgur.com/uEdT5Vy.jpeg) (https://pbs.twimg.com/media/HN0oNXUbIAA6cR_.jpg)(https://media-cdn.seeedstudio.com/media/catalog/product/cache/bb49d3ec4ee05b6f018e93f896b8a25d/3/-/3-100093876-sensecap-meshtracker-x1-for-meshtastic.jpg)-->|[Seeed&nbsp;Store](https://www.seeedstudio.com/sensecap-meshtracker-x1-meshtastic-gps-tracker-p-6935.html)

<br>

## Quick start

<!--
> [!IMPORTANT]  
> **Card Edition Mk.III** is currently supported by recent [**Maintenance Update 1.9.2**](https://github.com/lyusupov/SoftRF/releases/tag/1.9.2) ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg)  only.
-->

Use [**these instructions**](https://github.com/lyusupov/SoftRF/wiki/Card-Edition-Mark-III.-Quick-start) to start operating with your delivered **Card Mk.III** device.<br>

<br>

## Settings

[<img src="https://github.com/lyusupov/SoftRF/blob/master/documents/images/SoftRF_Tool-7.jpg" width="600">](https://github.com/lyusupov/SoftRF/wiki/SoftRF-Configuration-Tool)

<!--<img width="538" height="661" src="https://github.com/user-attachments/assets/29e4649c-bb39-4244-a5b4-2ba049466fab" />-->
<!--<img width="538" src="https://github.com/user-attachments/assets/9304bdec-0022-41ab-b758-71facd057ba8" />-->
<img width="600" src="https://github.com/lyusupov/SoftRF/blob/master/documents/images/Card3-4.jpg" />

<br>
<br>

Procedure of settings change is explained [on this page](https://github.com/lyusupov/SoftRF/wiki/Badge-settings).

Basic (radio) settings description is located [here](https://github.com/lyusupov/SoftRF/wiki/Settings).<br>

> [!IMPORTANT]  
> **ADS-B** and EASA **ADS-L** radio protocols selection is not applicable with current version of **SoftRF Tool** app for Android - use
> * [**SoftRF Configurator**](https://github.com/egzumer/softrf_configurator) app or
> * [**Online Tool**](http://soaringweather.no-ip.info/SoftRF/basic.html) method instead.
>
> <img width="533" src="https://github.com/user-attachments/assets/50f830c2-acbf-4e33-bd1b-784ab686f568" />

> [!TIP]
> One more third-party [**Online Tool**](https://gh4chris.github.io/SoftRF-online-configurator/) ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg) has been contributed recently.

### Default settings

Protocol|Aircraft type
---|---
FANET|Paraglider

If you are an application developer and you think about to add the **Card Mk.III** configuration menu into your software, please, use:
* [C/C++ header file](https://github.com/lyusupov/SoftRF/blob/master/software/app/interface/SoftRF.h) 

<br>

## LEDs

**Green** LED indicates the unit power on status.<br>
Flashing **green** LED indicates low battery charge level.

Flashing **Blue** LED indicates that the device is looking for a [Bluetooth connection](https://github.com/lyusupov/SoftRF/wiki/Card-Edition-MkIII#bluetooth-le) _( with any smartphone or tablet )_.<br>
Steady **Blue** LED indicates that the Bluetooth connection is established.

## Buzzer

The buzzer makes a four-tone sound at boot time to indicate completion of initialization sequence.

It plays a short melody at very first GNSS fix. A positive GNSS fix is required to start transmitting of radio packets and to decode received ones properly.

This video is a courtesy of Seeed Studio Lab. Watch it with the audio on.

https://github.com/user-attachments/assets/22d6f9df-4e96-4315-ac8d-6abe5bf33ddd

<br>

When air traffic situation needs attention from a pilot - the **Card Mk.III** makes one tone beep.

<br>

## Button

When unit is **Off**:<br>
- press and release the button to turn the unit **On**.

This video is a courtesy of Seeed Studio Lab. Watch it with the audio on.

https://github.com/user-attachments/assets/0188259e-f6ed-4651-874c-1f60564cd9bb

<br>

When unit is **On**:<br>
- press, keep holding for 2 seconds then release the button to turn the unit **Off**.

> [!IMPORTANT]
> The **Off** button function has no effect until completion of boot sequence indicated by the buzzer sound.

This video is a courtesy of Seeed Studio Lab.

https://github.com/user-attachments/assets/296fcb37-a642-41fb-9a61-df698b05974d

<br>

## Bluetooth LE

Factory default data output setting is to deliver GNSS and air traffic information over Bluetooth LE in NMEA plain-text format.

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/Badge-24.jpg)

<br>

This data is sufficient for an app _(such as XCSoar)_ to facilitate a **Radar** view: 

<br>

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Badge-13.jpg)

<br>

These Bluetooth LE services are available:
* UART
* Battery
* Bluefruit device information
* OTA firmware update

<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/Badge-26.jpg" height="515" width="300">

<br>
<br>

This is a list of mobile applications that are known good to operate with the **Card Mk.III** over Bluetooth LE:
* [SoftRF Tool](https://github.com/lyusupov/SoftRF/wiki/SoftRF-Configuration-Tool) ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg)
* [SoftRF Configurator](https://github.com/egzumer/softrf_configurator) ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg)
* [XCSoar](https://play.google.com/store/apps/details?id=org.xcsoar)
* [LK8000](https://play.google.com/store/apps/details?id=org.lk8000.beta)
* [Bluefruit Connect](https://play.google.com/store/apps/details?id=com.adafruit.bluefruit.le.connect)
* [nRF Connect for Mobile](https://play.google.com/store/apps/details?id=no.nordicsemi.android.mcp)
* [Serial Bluetooth Terminal](https://play.google.com/store/apps/details?id=de.kai_morich.serial_bluetooth_terminal)
* [FlySkyHy](https://flyskyhy.com/)
* [XCTrack](https://xctrack.org/)
* [Enroute Flight Navigation](https://akaflieg-freiburg.github.io/enroute/)
* [VFRnav](https://vfrnav.com/)
* [SkyTraffic Radar](https://github.com/Adelsdorfer/SkyTraffic_Radar) ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg)

Please, use the [**Bluetooth LE** page](https://github.com/lyusupov/SoftRF/wiki/Badge-Edition.-Bluetooth-LE) for **Badge Edition** to get more information.

<br>

## ADS-B receive example

Likely the most simple way to check ADS-B receive feature ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg) is to use [**SoftRF Configurator**](https://github.com/egzumer/softrf_configurator) ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg) app for Android.

See this **Settings** screenshot as a reference

![](https://github.com/lyusupov/SoftRF/blob/master/documents/images/Card3-5.jpg)

<br>

A few tips to understand **Map view** layout

![](https://github.com/lyusupov/SoftRF/blob/master/documents/images/Card3-6.jpg)

<br>

These are some traffic details shown by **XCSoar** app.<br>
One can consider it as an evidence that **Card Mk.3** built-in antenna is usable for ADS-B receive purpose **up to 70+ km** in range.

![](https://github.com/lyusupov/SoftRF/blob/master/documents/images/Card3-7.jpg)

<br>

## UAT receive example

<!--
> [!IMPORTANT]
> For the time being, in order to use the **UAT** feature - one should [**build and install the SoftRF firmware binary**](https://github.com/lyusupov/SoftRF/tree/master/software/firmware/source#nrf52840) by him/herself.<br>
-->

Choose **UAT** radio protocol first, then store this setting.

![](https://github.com/lyusupov/SoftRF/blob/master/documents/images/Card3-9.jpg)

<br>

There is no actual UAT @ 978 MHz traffic at our location.<br>
In order to validate this feature we have used [**a self-made test signal source**](https://github.com/lyusupov/UAT-test-signal).

<img src="https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/uat-normal-8.jpg" width="700">

<br>
<br>

Open the Map view of [**SoftRF Configurator**](https://github.com/egzumer/softrf_configurator) app

![](https://github.com/lyusupov/SoftRF/blob/master/documents/images/Card3-10.jpg)

<br>

## Air pressure sensor

<img src="https://media-cdn.seeedstudio.com/media/catalog/product/cache/bb49d3ec4ee05b6f018e93f896b8a25d/7/-/7-100093876-sensecap-meshtracker-x1-for-meshtastic.jpg" width="500">


SoftRF operates with [**Pressure Altitude**](https://en.wikipedia.org/wiki/Pressure_altitude) that belongs to the [**International Standard Atmosphere** (ISA)](https://en.wikipedia.org/wiki/International_Standard_Atmosphere) definition.

The values from **Goermicro SPA06 air pressure sensor** ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg) are in use for:
1) reporting of your aircraft climb or descent rate over radio. So other traffic will be able to anticipate convergence with you and make an avoidance maneuver well in advance ; <sup>4</sup>
2) reporting of your aircraft Pressure Altitude and climb/descent rate over NMEA or GDL90 data protocols to an application software connected to your **Card Mark III**, such as: **XCSoar**, **LK8000**, **ForeFlight**, **Avare**, **SkyDemon**, etc...

<sup>4</sup> - some of the radio protocols do not support climb/descent rate reporting.<br>

<br>

## Device Id

When a user wants to register a SoftRF device in OGN or other aircrafts database - it's Id can be obtained with assistance of **SoftRF Tool** application.

Protocol|Id
---|---
OGNTP<br>Legacy<br>P3I<br>ADS-B<br>ADS-L<br>PRoL|![](https://github.com/user-attachments/assets/4e81e60c-1ebc-4737-a7a8-c7030908b6f4)
FANET|![](https://github.com/user-attachments/assets/b664d0f3-2e45-4f76-a66b-86de369a54c9)

<br>

## Battery life

Current consumption from 3.7 Volt battery:

Mode|Average current
---|--- 
Active|<p align="center">40 mA</p>
Sleep&nbsp;<sup>5</sup>|<p align="center">0.6 mA</p>

<sup>5</sup> - the value may vary depending on the firmware version

<br>

These screenshots are courtesy of Seeed Studio Lab.

### Active

<img width="800" src="https://github.com/user-attachments/assets/6e61634d-114e-4cd3-84e8-2b5b2c1d9525" />

<br>

### Sleep

<img width="800" src="https://github.com/user-attachments/assets/900d1f65-c056-4944-9205-35564c71fb51" />

<br>
<br>

Operating time from a full charge depends on your actual battery capacity.

When battery charge level is getting low - the green LED will start flashing to indicate that charging is necessary.<br>
When battery charge level is almost "zero" - the **Card Mark III** will enter into low power (`deep sleep`) mode.

### Charging

* device is **ON**

Use a Bluetooth LE app, such as [**SoftRF Configurator**](https://github.com/egzumer/softrf_configurator), to monitor charging progress / battery voltage.

<br>

<img src="https://github.com/user-attachments/assets/6d9913b4-e072-400e-bf8c-b3a2e3b87f8e" width="400">

<br>
<br>

* device is in **Sleep**

A tool like that can help to realize when charging process is complete.

<!--<img src="https://pcus.ru/image/cache/catalog/products/debug/usb-device/usb-doctor22-1000x1340.JPG" width="250">-->
<img width="300" src="https://github.com/user-attachments/assets/ff82eafb-4fef-437c-86cf-3c7793be86f2" />
<br>

<br>

## Optional equipment

### SkyView

[**SkyView EZ**](https://github.com/lyusupov/SoftRF/wiki/SkyView-EZ) ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg) is a DIY companion device for **SoftRF Card Edition Mark III**.<br>
Recommended connection method is Bluetooth LE.

<br>

<p>&nbsp;&nbsp;&nbsp;<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/skyview-29-holder.jpg" height="296" width="243"></p>

<br>

[**SkyView Pico**](https://github.com/lyusupov/SoftRF/wiki/SkyView-Pico)

<p>&nbsp;&nbsp;&nbsp;<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/skyview-46.jpg" height="347" width="243"></p>

<br>

### WebTop

**SoftRF** [**WebTop USB**](https://github.com/lyusupov/SoftRF/wiki/WebTop-USB) (USB to Wi-Fi adapter)

<p><img src="https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Card3-8.jpg" width="600"></p>

<br>

<img src="https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Card-11.jpg" width="400">

<br>

<!--## 3D Accessories

[**Dock**](https://www.printables.com/model/1022239-seeed-sensecap-t1000-dock)

<img src="https://media.printables.com/media/prints/1022239/images/7762626_19f091bd-6262-4e13-8153-4bc9e78278cb_6d1be72d-d107-4435-bb4f-92d4a1c183b4/thumbs/inside/1600x1200/jpg/107-img_1071.webp" width="400"><br>

[**Frame**](https://www.printables.com/model/1069177-seeed-studio-sensecap-t1000-e-caseframeholder)

<img src="https://media.printables.com/media/prints/1069177/images/8090302_1101bc2e-ac13-4d12-83ac-f5b691d1e70f_da571c39-673b-4f28-8851-255492afb4ba/thumbs/inside/1600x1200/jpg/p_20241111_124313.webp" width="400"><br>

[**Holster**](https://www.printables.com/model/1070854-holster-for-seeed-studio-t1000-e-meshtastic-tracke)

<img src="https://media.printables.com/media/prints/1070854/images/8102520_36e1eb5f-c692-4ce8-817c-b074fe51f542_5787b8db-163a-4535-a59f-abc128feba6d/thumbs/inside/1600x1200/jpg/img_5162.webp" width="400">

<br>-->

<br>

## Use of multiple SoftRF units

In this scenario we will operate
* [**Card Edition**](https://github.com/lyusupov/SoftRF/wiki/Card-Edition) with **FANET** radio protocol
* [**Card Edition Mark III**](https://github.com/lyusupov/SoftRF/wiki/Card-Edition-MkIII)&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg) with **ADS-B**&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg) radio protocol

Follow [Settings](https://github.com/lyusupov/SoftRF/wiki/Card-Edition-MkIII#settings) section of this page to assign **ADS-B** to **Card Mk.III**

<br>

Connect each of the devices to XCSoar application.

![](https://github.com/lyusupov/SoftRF/blob/master/documents/images/duo-3.jpg)

<br>

The picture below indicates that two proper NMEA flows are accepted by XCSoar as valid data sources

![](https://github.com/lyusupov/SoftRF/blob/master/documents/images/duo-4.jpg)

The radar screen is able to show air traffic that comes over two different radio protocols

<img width="600" src="https://github.com/user-attachments/assets/5c39fe47-61eb-4471-acce-b2190bd80e2a" />

<br>
<br>

## Additional information on MeshTracker X1

1. [Seeed Studio MeshTracker X1 Wiki](https://wiki.seeedstudio.com/meshtracker_x1_intro/)

<br>

## Troubleshooting

Please, use the [**Troubleshooting Info** ](https://github.com/lyusupov/SoftRF/wiki/Card-Edition#troubleshooting) page for a **Card Edition**.

Location of **S**erial **W**ire **D**ebug (SWD) pads on the **MeshTracker X1** PCB is shown in this photo _( courtesy of Seeed Studio Lab )_.

<br>

<img width="800" src="https://github.com/user-attachments/assets/635667c2-5df3-4829-b15c-311957e2d258" />

<br>
