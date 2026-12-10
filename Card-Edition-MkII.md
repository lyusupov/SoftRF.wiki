<!--<img width="600" src="https://lilygo.cc/cdn/shop/files/LILYGO-T-ECHO-CARD_8.jpg" />-->
<!--<img width="600" src="https://img.tindie.com/images/resize/mVa0Li0uYeTfmlXGjrvmbJC0iNQ=/p/full-fit-in/2336x1752/i/56359/products/2026-08-03T03:58:46.816Z-H791%E4%BA%A7%E5%93%81%E5%9B%BE%2005.jpg" />-->
![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/Card2-1.jpg)

<br>

* [Compatibility](https://github.com/lyusupov/SoftRF/wiki/Card-Edition-MkII#compatibility-1)
* [Card Mark II vs Card](https://github.com/lyusupov/SoftRF/wiki/Card-Edition-MkII#card-mark-ii-vs-card)
* [Disclaimer](https://github.com/lyusupov/SoftRF/wiki/Card-Edition-MkII#disclaimer)
* [Bill of materials](https://github.com/lyusupov/SoftRF/wiki/Card-Edition-MkII#bill-of-materials)
* [Quick start](https://github.com/lyusupov/SoftRF/wiki/Card-Edition-MkII#quick-start)
* [Settings](https://github.com/lyusupov/SoftRF/wiki/Card-Edition-MkII#settings)
* [LEDs](https://github.com/lyusupov/SoftRF/wiki/Card-Edition-MkII#leds)
* [Buzzer](https://github.com/lyusupov/SoftRF/wiki/Card-Edition-MkII#buzzer)
* [Speaker](https://github.com/lyusupov/SoftRF/wiki/Card-Edition-MkII#speaker)&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg)
    * [Voice files installation](https://github.com/lyusupov/SoftRF/wiki/Card-Edition-MkII#voice-files-installation)
* [Buttons](https://github.com/lyusupov/SoftRF/wiki/Card-Edition-MkII#buttons)
* [Screen pages](https://github.com/lyusupov/SoftRF/wiki/Card-Edition-MkII#screen-pages)
* [Bluetooth LE](https://github.com/lyusupov/SoftRF/wiki/Card-Edition-MkII#bluetooth-le)
* [Battery life](https://github.com/lyusupov/SoftRF/wiki/Card-Edition-MkII#battery-life)
* [Solar panel](https://github.com/lyusupov/SoftRF/wiki/Card-Edition-MkII#solar-panel)
* [Optional equipment](https://github.com/lyusupov/SoftRF/wiki/Card-Edition-MkII#optional-equipment)
    * [SkyView](https://github.com/lyusupov/SoftRF/wiki/Card-Edition-MkII#skyview)
    * [WebTop](https://github.com/lyusupov/SoftRF/wiki/Card-Edition-MkII#webtop)
* [Useful links](https://github.com/lyusupov/SoftRF/wiki/Card-Edition-MkII#additional-information-on-t-echo-card-product)

<br>

**Card Edition Mark II** is a successor of SoftRF [**Card Edition**](https://github.com/lyusupov/SoftRF/wiki/Card-Edition)&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg).

It is supposed to require minimal skills from a builder to begin with and gives an opportunity to evaluate if the SoftRF technology is appropriate for your needs.<br>

**Card Edition Mark II** is based on third-party's hardware - [**LilyGO T-Echo Card**](https://github.com/lyusupov/SoftRF/wiki/Card-Edition-MkII#bill-of-materials) product, which is available for direct purchase from manufacturer at more or less reasonable price ( 50+ USD ).

<img width="600" src="https://img.tindie.com/images/resize/gtNq9v50P-ayaFmLIY9Mo2yzAig=/p/full-fit-in/2336x1752/i/56359/products/2026-08-03T03:58:46.816Z-H791%E4%BA%A7%E5%93%81%E5%9B%BE%2009.jpg" />

The **T-Echo Card** is an example of cutting edge technology. It contains
* Nordic nRF52840 Low Power MCU
* Semtech SX1262 Long Range Low Power RF Transceiver **with TCXO** clock source
* Quectel L76K GNSS Receiver
* 0.42" I<sup>2</sup>C OLED display
* Zetta ZD25WQ32B 4 Mbytes QSPI flash memory storage
* TDK InvenSense ICM-20948 Inertial Measurement Unit

<!--<img width="800" src="https://cdn.shopify.com/s/files/1/0617/7190/7253/files/LILYGO-T-CHO.png" />-->

<img width="800" src="https://img.tindie.com/images/resize/nCJuNCCbZoshI8Y9HQ_Gj03CUzA=/p/full-fit-in/2336x1752/i/56359/products/2026-08-03T03:58:46.816Z-T-Echo%20Card.jpg" />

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
No "bells and whistles" so far.<br>

<br>

## Card Mark II vs Card 

This is a picture of [**Card Classic**](https://github.com/lyusupov/SoftRF/wiki/Card-Edition) &nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg) _( left )_ and **Card Mk.II**&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg)  _( right )_ Editions, side by side.

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/Card2-2.jpg)

<br>

Edition|[Card](https://github.com/lyusupov/SoftRF/wiki/Card-Edition)&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg)|Card Mk II&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg)
---|---|---
First appearance|2024|2026
Manufacturer|Seeed Studio|LilyGO
SoC|Nordic nRF52840|Nordic nRF52840
QSPI flash memory|_not specified_ <sup>3</sup>|4 MB
sub-1GHz radio|Semtech LR1110|Semtech SX1262
sub-1GHz antenna|internal, PCB|internal, spring
Battery|Li-Ion 700 mAh|Li-Ion 800 mAh
Solar Panel||0.25W, 5V&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg)
GNSS receiver|Airoha AG3335|HZM AT6558
Display||0.42" OLED 72x40&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg)
USB|2.0 device|2.0 device
LED|green|3 pcs. RGB
Button(s)|1 pc.|3 pcs.
Buzzer|1 pc.|1 pc.
Audio||MAX98357 I2S DAC/AMP&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg)<br>1W speaker&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg)<br>MP34DT05  MEMS microphone
Sensors|QMA6100P accelerometer<br>light<br>temperature|TDK InvenSense ICM-20948 IMU
Water and dust<br>resistance|[IP65](https://en.wikipedia.org/wiki/IP_code)|[IP66](https://en.wikipedia.org/wiki/IP_code)
Certificates|[FCC](https://fcc.report/FCC-ID/Z4T-T1000-E)&nbsp;&nbsp;[CE](https://files.seeedstudio.com/Seeed_Certificate/documents_certificate/114993369-CE.pdf)|pending
Weight (g)|32|53
Thickness (mm)|6.5|9.5

<sup>3</sup> - QSPI flash memory is not reported in the Seeed T1000-E specs. However, some of the hardware revisions [may (or may not) have this feature](https://github.com/Seeed-Studio/Adafruit_nRF52_Arduino/blob/1.1.10/variants/Seeed_Tracker_T1000_E_LoRaWAN/variant.h#L69-L80) available ;<br>

<br>

## Disclaimer

Source code of SoftRF firmware for Card Edition Mark II is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.

Author of SoftRF firmware:
- will reject any hardware related claims associated with LilyGO T-Echo Card. Ask for support from seller or manufacturer ;
- reserves the right to suspend or terminate support of the LilyGO T-Echo Card device in the firmware at any time.

For the time being ( Jul '26 ) there were **no** critical hardware issues reported for current version of the LilyGO T-Echo Card. However things my change over the time...<br>
If you have issues with bringing up your new LilyGO T-Echo Card or just not happy with the device - be prepared to execute your Purchase Protection plan.

<br>

## Bill of materials

Number|Part|Qty|Picture|Source
---|---|---|---|--- 
1|LilyGO<br>T-Echo<br>**Card**|1|![](https://img.tindie.com/images/resize/wibmy1YaN9WIDhVkvvMNlSV96II=/p/full-fit-in/2336x1752/i/56359/products/2026-08-03T03:58:46.816Z-H791%E4%BA%A7%E5%93%81%E5%9B%BE%2014.jpg)<!--(https://cdn.shopify.com/s/files/1/0617/7190/7253/files/LILYGO-T-ECHO-CARD_5.jpg)-->|[LilyGO&nbsp;Store](https://lilygo.cc/products/t-echo-card)<br>[AliExpress](https://www.aliexpress.com/item/1005012889890391.html)

<br>

## Quick start

> [!IMPORTANT]  
> **Card Edition Mk.II** is currently supported by recent [**Maintenance Update 1.9.2**](https://github.com/lyusupov/SoftRF/releases/tag/1.9.2) ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg)  only.

<!--
> [!IMPORTANT]  
> For the time being, users of **Card Edition Mk.II** should [**build the SoftRF firmware binary**](https://github.com/lyusupov/SoftRF/tree/master/software/firmware/source#nrf52840) by themselves.

> [!TIP]  
> One can try a **Beta** version of the Card Mk.II firmware binary [**from this location**](https://github.com/user-attachments/files/30921174/SoftRF_TEcho_Card_14.zip).
-->

1. follow [these instructions](https://github.com/lyusupov/SoftRF/tree/master/software/firmware/binaries#nrf52840) to install the firmware ;
2. use [instructions for Card Edition](https://github.com/lyusupov/SoftRF/wiki/Card-Edition.-Quick-start) to start operating with your delivered **Card Mk.II** device.<br> Begin with **Step 9**.

<br>

## Settings

[<img src="https://github.com/lyusupov/SoftRF/blob/master/documents/images/SoftRF_Tool-7.jpg" width="600">](https://github.com/lyusupov/SoftRF/wiki/SoftRF-Configuration-Tool)

<img width="538" src="https://github.com/user-attachments/assets/29e4649c-bb39-4244-a5b4-2ba049466fab" />

<br>
<br>

Procedure of settings change is explained [on this page](https://github.com/lyusupov/SoftRF/wiki/Badge-settings).

Basic (radio) settings description is located [here](https://github.com/lyusupov/SoftRF/wiki/Settings).<br>

> [!IMPORTANT]  
> **ADS-B** and EASA **ADS-L** radio protocols selection is not applicable with current version of **SoftRF Tool** app for Android - use
> * [**SoftRF Configurator**](https://github.com/egzumer/softrf_configurator) app or
> * [**Online Tool**](http://soaringweather.no-ip.info/SoftRF/basic.html) method instead.

> [!TIP]
> One more third-party [**Online Tool**](https://gh4chris.github.io/SoftRF-online-configurator/) ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg) has been contributed recently.

### Default settings

Protocol|Aircraft type
---|---
FANET|Paraglider

If you are an application developer and you think about to add the **Card Mk.II** configuration menu into your software, please, use:
* [C/C++ header file](https://github.com/lyusupov/SoftRF/blob/master/software/app/interface/SoftRF.h) 

<br>

## LEDs

Green LED **C** indicates unit power on status.<br>
<!--Flashing green LED indicates low battery charge level.-->

<br>

## Buzzer

The buzzer makes a four-tone sound at boot time to indicate completion of initialization sequence.

It plays a short melody at very first GNSS fix. A positive GNSS fix is required to start transmitting of radio packets and to decode received ones properly.

When air traffic situation needs attention from a pilot - the **Card Mk.II** makes one tone beep.

## Speaker

The speaker is in use to give voice traffic alerts. Watch this video with audio enabled.

https://github.com/user-attachments/assets/0543ae7b-2d60-4757-babf-b9be252c7a93

<br>

### Voice files installation

1. Power on the **Card Mk.II** and wait until completion of the boot sequence. Connect the device to your PC using the USB cable provided

2. A pop-up message may come up to indicate that some disk needs to apply a certain format procedure. Confirm to format this 4 Mbyte storage with default FAT filesystem settings. Recommended volume name is **DATA**

3. Create **Audio** folder on the disk

4. Download [this ZIP file](https://github.com/lyusupov/SoftRF/raw/master/software/data/Audio/google_speech_voices.zip) from [this location](https://github.com/lyusupov/SoftRF/tree/master/software/data/Audio)

5. Extract certain files from the ZIP archive into the **Audio** folder. The filesystem of your USB disk should look like that:

<br>

<img width="800" src="https://github.com/user-attachments/assets/97b1af41-b728-490c-93ec-9de2a0cfd822" />

6. Make safe disconnect of the **Card Mk.II** disk from the PC.

7. Reboot the **Card Mk.II** by press and release of RESET button.

<br>

## Buttons

### User button (C) function

When unit is **Off**:<br>
- press and release the button **C** to turn the unit **On**.

When unit is **On**:<br>
- press and release button **C** to cycle between [screen pages](https://github.com/lyusupov/SoftRF/wiki/Card-Edition-MkII#screen-pages) available, or
- press, keep holding for 2 seconds then release the button **C** to turn the unit **Off**.

> [!IMPORTANT]
> The **Off** button function has no effect until completion of boot sequence indicated by the buzzer sound.

### Reset button function

- press and release Reset button one time to restart the SoftRF unit, or
- press and release Reset button 2 times to proceed into [firmware download mode](https://github.com/lyusupov/SoftRF/tree/master/software/firmware/binaries#nrf52840).

<br>

## Screen pages

<img src="https://user-images.githubusercontent.com/5849637/121484632-135e5400-c9d8-11eb-80e7-fb70bc3a43e6.jpg" width="600">

<br>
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

This is a list of mobile applications that are known good to operate with the **Card Mk.II** over Bluetooth LE:
* [SoftRF Tool](https://github.com/lyusupov/SoftRF/wiki/SoftRF-Configuration-Tool) ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg)
* [SoftRF Configurator](https://github.com/egzumer/softrf_configurator) ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg)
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

## Battery life

Current consumption from 3.7 Volt battery:

Mode|Average current
---|--- 
Active|<p align="center">47 mA</p>
Sleep|<p align="center">TBD</p> 

Operating time from a full charge depends on your actual battery capacity.

<br>

## Solar panel

<img width="300" src="https://github.com/user-attachments/assets/646df210-5995-40a0-af10-9a45b7ccfb39" />

Best current supply from the solar panel rated to **0.25W @ 5V** will likely not exceed **50 mA**.<br>
This means that the panel can be considered as an auxiliary power source to extend the SoftRF device operating time from
a fully charged battery.

<br>

## Optional equipment

### SkyView

[**SkyView EZ**](https://github.com/lyusupov/SoftRF/wiki/SkyView-EZ) ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg) is a DIY companion device for **SoftRF Card Edition Mark II**.<br>
Recommended connection method is Bluetooth LE.

<br>

<p>&nbsp;&nbsp;&nbsp;<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/skyview-29-holder.jpg" height="296" width="243"></p>

<br>

[**SkyView Pico**](https://github.com/lyusupov/SoftRF/wiki/SkyView-Pico)

<p>&nbsp;&nbsp;&nbsp;<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/skyview-46.jpg" height="347" width="243"></p>

<br>

### WebTop

**SoftRF** [**WebTop USB**](https://github.com/lyusupov/SoftRF/wiki/WebTop-USB) (USB to Wi-Fi adapter)

<!--<p><img src="https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Card-9.jpg" height="331">&nbsp;&nbsp;<img src="https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Card-10.jpg" height="331"></p>-->

<br>

<img src="https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Card-11.jpg" width="400">

<br>

## Additional information on T-Echo Card product

1. [LilyGO&#174; product info](https://lilygo.cc/products/t-echo-card)
2. [LilyGO&#174; **T-Echo Card** Wiki](https://wiki.lilygo.cc/products/t-echo-series/t-echo-card/)
3. LilyGO&#174; **T-Echo Card** [Video on YouTube](https://www.youtube.com/watch?v=ttLyKe1P4TI)
4. LilyGO&#174; **T-Echo Card** [product support pages on GitHub](https://github.com/Xinyuan-LilyGO/T-Echo-Card)
5. [Schematics](https://github.com/Xinyuan-LilyGO/T-Echo-Card/blob/main/project/T-Echo-Lite-Card_V1.0.pdf) ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg)
