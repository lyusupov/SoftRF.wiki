<!--![](https://lilygo.cc/cdn/shop/files/LILYGO-T-BEAM-1W_8.jpg?width=600)-->
![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/Prime4-1.jpg)

<br>

* [Compatibility](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkIV#compatibility-1)
* [ADS-B Out remark](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkIV#ads-b-out-remark)
* [Certificates](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkIV#certificates) ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg)
* [Prime Mark IV vs Mark III and II](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkIV#prime-mark-iv-vs-mark-iii-and-ii)
* [Disclaimer](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkIV#disclaimer)
* [Bill of materials](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkIV#bill-of-materials)
    * [Required](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkIV#required) ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/updated-icon.gif)
    * [Recommended](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkIV#recommended)
    * [Optional](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkIV#optional)
* [Quick start](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkIV#quick-start)
* [Settings](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkIV#settings)
* [Antennas](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkIV#antennas)
* [Buttons](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkIV#buttons)
* [Screen pages](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkIV#screen-pages)
* [Serial port](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkIV#serial-port)
* [Sensor](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkIV#sensor)
* [Flight Recorder](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkIV#flight-recorder) ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg)
* [Aircrafts database](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkIV#aircrafts-database)
* [Enclosure](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkIV#enclosure)
* [Optional equipment](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkIV#optional-equipment)
* [Use of multiple SoftRF units](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkIV#use-of-multiple-softrf-units)
* [ADS-B Troubleshooting](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkIV#ads-b-troubleshooting)
* [Useful links](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkIV#additional-information-on-t-beam-1w2-board) 

<br>

**Prime Edition Mark IV** is a direct successor of SoftRF [**Prime Edition Mark II**](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkII) and [**Prime Edition Mark III**](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkIII).

It is supposed to require minimal skills from a builder to begin with and gives an opportunity to evaluate if the SoftRF technology is appropriate for your needs.<br>

**Prime Edition Mark IV** is based upon a partner's hardware - [**LilyGO&#174; T-Beam 1W2 LR2021**](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkIV#bill-of-materials) board, which is available for direct purchase from manufacturer at more or less reasonable price ( 50+ USD ).

<br>

<!--![](https://lilygo.cc/cdn/shop/files/LILYGO-T-BEAM-1W_9.jpg?width=400)-->
<!--![](https://cdn.shopify.com/s/files/1/0617/7190/7253/files/T-BEAM_1W.jpg?width=800)-->
![](https://cdn.shopify.com/s/files/1/0617/7190/7253/files/T-Beam-1W2-LILYGO_9.jpg?width=800)
<!--<img width="800" src="https://ae-pic-a1.aliexpress-media.com/kf/S9b7a0c0358824ba79c387202694864352.jpg" />-->

**LilyGO&#174; T-Beam 1W2** uses the most recent and advanced Semtech [**LR2021**](https://www.semtech.com/products/wireless-rf/lora-plus/lr2021) ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg) multi-band radio on the market
* sub-1 GHz band
* 2.1 GHz [S-band](https://en.wikipedia.org/wiki/S_band) 
* 2.4 GHz ISM band
* OOK modem @ 2 MBPS - [**ADS-B ES @ 1090 MHz**](https://github.com/lyusupov/SoftRF/wiki/SoftRF-LoRa-module#ads-b)  ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg)
* FSK modem @ 1041 KBPS - **ADS-B UAT @ 978 MHz**  ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg)

<img width="300" src="https://github.com/user-attachments/assets/3c6ccbb3-f5c8-40d4-8d4f-97f254246318" />

<!--![](https://lilygo.cc/cdn/shop/files/LILYGO-T-BEAM-1W_5.jpg?width=600)-->
![](https://cdn.shopify.com/s/files/1/0617/7190/7253/files/T-BEAM-1W_2.jpg?width=600)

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

<sup>1</sup> - it is necessary for a reader to distinguish the difference between statement "**compatible**"
and statement "**fully compatible**".<br>
&nbsp;&nbsp;&nbsp;&nbsp; SoftRF implements only a reasonable minimum of the protocols specs.
No "bells and whistles" so far.<br>
<sup>2</sup> - Reception of traffic 'downlink' frames only.

<!--
> [!IMPORTANT]
> For the time being, in order to use **UAT** @ 978 MHz receive feature - one should [**build and install the SoftRF firmware binary**](https://github.com/lyusupov/SoftRF/tree/master/software/firmware/source#esp32) by him/herself.<br>
-->

<br>

## ADS-B Out remark

No doubts that an amateur-built non-certified low-cost ADS-B transponder is possible.<br>
It was shown to public by our own "proof-of-concept" study for :
- 1090 ES (["ADSB-Out" GitHub project](https://github.com/lyusupov/ADSB-Out)) in 2017, and
- 978 UAT (["UAT-test-signal" GitHub project](https://github.com/lyusupov/UAT-test-signal)) in 2018 .

However, as a certified and instrument rated pilot with 20+ years of experience, in no way I will give a tool for every looser in the world, all he/she can afford is to spend 50 USD for the **LilyGO&#174; T-Beam 1W2**, to abuse the ADS-B technology and compromise my own flight safety and flight safety of every other air law abiding pilot.

SoftRF firmware does intentionally exclude every possibilities to transmit anything on 1090 _( or 978 )_ MHz radio frequency.<br>
Any attempt to contribute the transmit feature into SoftRF from aside will be blocked at very early stage.

<br>

## Certificates

Effective from August 19 of year 2026 the **LilyGO T-Beam 1W2** has the following certificate of compliance :

* (US) FCC ID : [**2ASYE-T-BEAM-1W**](https://fccid.io/2ASYE-T-BEAM-1W)

and effective from July 8 of year 2026 the product has these certificates as well :

* (EU) CE : [**EMC**](https://cdn.shopify.com/s/files/1/0617/7190/7253/files/CE-EMC__compressed_d556a6af-cd37-41f0-83e9-1dfe4057da7d.pdf?v=1793004171) , [**RED**](https://cdn.shopify.com/s/files/1/0617/7190/7253/files/CE-RF__compressed_2cb05366-01aa-465f-bffd-49310ef038e5.pdf?v=1793004169)

<br>

## Prime Mark IV vs Mark III and II

This is a picture of **Prime Editions** [**Mark II**](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkII) ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/updated-icon.gif) _( left )_ , [**Mark III**](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkIII) ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg)  _( center )_ and **Mark IV** ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg)  _( right )_ , side by side.

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/Prime4-2.jpg)

<br>
<br>

T-Beam|[Classic](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkII)|[Supreme](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkIII) ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg)|1W2 ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg)
---|---|---|---
First appearance|2018|2023|2026
Manufacturer|LilyGO|LilyGO|LilyGO
SoC|ESP32|ESP32-**S3**|ESP32-**S3**
LF clock source||**`32K XTAL`**|
Flash memory|4 MB|8 MB|**`16 MB`**
PSRAM|8 MB|8 MB|8 MB
Wi-Fi|802.11 b/g/n|802.11 b/g/n|802.11 b/g/n
Bluetooth|4.2 **`Classic`** and LE|5 LE only|5 LE only
sub-1GHz radio|SX1276 or SX1262|SX1262 or LR1121|**LR2021**&nbsp; ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg)
Max. Tx power|20 or 22 dBm|22 dBm|**33 dBm** ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg)
PMU|AXP192 or AXP2101|AXP2101|
Battery|18650 Li-Ion|18650 Li-Ion|F550 Li-Ion
GNSS|Ublox NEO-6 or NEO-8|**`Ublox M10`** or Quectel L76K|Quectel L76K
Display|optional 0.96" OLED|built-in **`1.3" OLED`**|built-in **`1.3" OLED`**
USB||**`2.0 FS`**<br>**`Client/Host`**|**`2.0 FS`**<br>**`Client/Host`**
Air pressure sensor||**`BME280`**|
IMU||**`QMI8658`**|
Magnetometer||**`QMC6310`**|
RTC||**`PCF8563`**|
Card||**`micro-SD`** _(SPI only)_|**`micro-SD`** _(SPI only)_

### Summary

New **Prime Edition Mark IV** ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg)

* **PROS**
    * can **receive ADS-B** ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg) air traffic @ 1090 MHz<br><br><img width="400" src="https://github.com/user-attachments/assets/a386479b-1c9b-401b-9537-8a1f5325b85f" /><br>
    * can **receive UAT** ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg) air traffic @ 978 MHz<br>
<br><img width="400"  src="https://github.com/user-attachments/assets/1ad4cee0-213e-481d-af0b-1deae92d6d8a" /><br>
    * able to **transmit more than 1 Watt** of power in the world regions where it is allowed

* **CONS**
    * no built-in **air pressure**, IMU and magnetometer sensors
    * uses a budget class GNSS receiver
    * unable to self-charge F550 battery when connected to a USB power source

<!--<img width="400" src="https://github.com/user-attachments/assets/026b5d02-570b-47fc-8091-4658cab66b2d" />-->
<br>

> [!TIP]
> For numerous happy users of SoftRF [**Prime Mk.III**](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkIII) there is [**a scenario**](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkIV#use-of-multiple-softrf-units)&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg)<br>
> to continue operate this device in the same way as before <br>
> while dedicating [**Prime Mark IV**](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkIV)&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg) for the purpose of **ADS-B**&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg) or **UAT**&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg) receive, when necessary.

<!--
> [!IMPORTANT]
> For the time being, in order to use the **UAT** feature - one should [**build and install the SoftRF firmware binary**](https://github.com/lyusupov/SoftRF/tree/master/software/firmware/source#esp32) by him/herself.<br>
-->

<br>

## Disclaimer

SoftRF firmware for **Prime Edition Mark IV** is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  

Author of SoftRF firmware:
- will reject any hardware related claims associated with LilyGO&#174; T-Beam 1W2 board. Ask for support from seller or manufacturer ;
- reserves the right to suspend or terminate support of LilyGO&#174; T-Beam 1W2 in the firmware at any time.

For the time being ( May '26 ) there were **no** critical hardware issues reported for current version of the LilyGO&#174; T-Beam 1W2 board. However things my change over the time...<br>
If you have issues with bringing up your new LilyGO&#174; T-Beam 1W2 or just not happy with the board - be prepared to execute your Purchase Protection plan.

<br>

## Bill of materials

### Required

Number|Part|Qty|Picture|Source
---|---|---|---|--- 
1|LilyGO&#174;<br>T-Beam 1W2 **LR2021**&nbsp;<sup>3</sup>|1|![](https://cdn.shopify.com/s/files/1/0617/7190/7253/files/LILYGO-T-BEAM-1W_3.jpg)|[LilyGO&nbsp;Store](https://lilygo.cc/products/t-beam-1w2)<br>[AliExpress](https://www.aliexpress.com/item/1005013576418979.html)<!--&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/updated-icon.gif)-->

<sup>3</sup> - **868 MHz** variant is applicable for these world regions: **EU**, **RU**, **NZ**, **SA**, **IN** ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **915 MHz** - **US**, **CA**, **AU**, **KR**, **IL**.<br>

> [!IMPORTANT]  
> Make sure that you are ordering **LR2021** ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg) variant of LilyGO&#174; T-Beam 1W2 device.<br>
> Earlier made **SX1262** or **LR1121** variants use previous Semtech radios which are not able to receive ADS-B @ 1090 MHz or UAT @ 978 MHz.

<br>

### Recommended

Number|Part|Qty|Picture|Source
---|---|---|---|---
2|Antenna <br>1090 MHz|1|![](https://github.com/lyusupov/SoftRF/blob/master/documents/images/bom/ant1.jpg)|[AliExpress](https://www.aliexpress.com/item/1005010562378335.html)
3|NP-F550 battery|1|![](https://ae-pic-a1.aliexpress-media.com/kf/S7ac643fe1a12467bb727971b6aec2eb8F.jpg_640x640.jpg)|[AliExpress](https://www.aliexpress.com/item/1005007778449134.html)
4|NP-F550 charger|1|![](https://ae-pic-a1.aliexpress-media.com/kf/S204a4028f7b842508d0937136562887c3.jpg_640x640.jpg)|[AliExpress](https://aliexpress.ru/item/1005007778449134.html?sku_id=12000042176067977)

<br>

### Optional

Number|Part|Qty|Picture|Source
---|---|---|---|---
5|Bosch BMP280 pressure sensor|1|![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/bom/bmp-280.jpg)|[AliExpress](http://s.click.aliexpress.com/e/Ole590MC)<br>
6|DuPont 4pin 1mm to 2.54mm adapter cable|1|![](https://github.com/lyusupov/SoftRF/blob/master/documents/images/bom/4ph1mm254mm.jpg)|[AliExpress](https://s.click.aliexpress.com/e/_DksASpH)

<br>

## Quick start

<!-- 
> [!IMPORTANT]  
> For the time being, users of **Prime Edition Mk.IV** should [**build the SoftRF firmware binary**](https://github.com/lyusupov/SoftRF/tree/master/software/firmware/source#esp32) by themselves.
-->

<!--
> [!IMPORTANT]  
> **Prime Edition Mk.IV** is currently supported by recent [**Maintenance Update 1.9.3**](https://github.com/lyusupov/SoftRF/releases/tag/1.9.3) ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg)  only.
-->

1. Make sure that [**TinyUF2** bootloader](https://github.com/adafruit/tinyuf2/releases) **specific to LilyGO T-Beam 1W2** is pre-installed on your board.<br>
If it is not - take the bootloader from [this location](https://github.com/adafruit/tinyuf2/releases/download/0.36.0/tinyuf2-lilygo_ttgo_tbeam_1w-0.36.0.zip) then use this illustration to install it by yourself. <br>Put ESP32-S3 into [**Service Mode**](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkIV#boot-button-function) before flashing.

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/ham-20.jpg)

<br>

When the bootloader is ready to accept a firmware binary - the **T-Beam 1W2** OLED screen looks like that:

<img width="400" src="https://github.com/user-attachments/assets/6a6f0129-4d42-463a-bcb5-e2c0c876a4d6" />

<br>
<br>

2. Use [instructions for **Prime Edition Mk.III**](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkIII.-Quick-start) to start operating with your delivered **Prime Mk.IV** device.<br> 

<br>

## Settings

Description of Web UI settings is located [here](https://github.com/lyusupov/SoftRF/wiki/Settings).

<br>

## Antennas

<img width="800" src="https://github.com/user-attachments/assets/bc10b770-94a1-4500-9ffe-63e4af6f07b4" />

<br>
<br>

868 MHz antenna that comes with the LilyGO&#174; T-Beam 1W2 is quite useful for it's original purpose.

> [!TIP]  
> The factory antenna specs are available [on the LilyGO GitHub page](https://github.com/Xinyuan-LilyGO/LilyGo-LoRa-Series/blob/master/docs/datasheet/T-Beam-1W-Sub1G.pdf)

<img width="400" src="https://github.com/user-attachments/assets/9f649977-da9c-4bb0-9195-860d8c1efc3f" />

<br>
<br>

However, an ADS-B antenna _( purchased separately )_ performs much better for the 1090 MHz band.

<p><img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/Retro2-11.jpg" width="400"></p>

<br>

## Buttons

<img width="516" height="357" alt="image" src="https://github.com/user-attachments/assets/9a5a678f-7a82-4865-a998-d0f747d9be3c" />

<!--### USER button function

When unit is in **Sleep**:<br>
- press, wait then release USER button to turn the unit **On**.

When unit is **On**:<br>
- press and release USER button to scroll onto next OLED information page, or
- press and keep holding USER button _(until the OFF message will appear on the OLED)_ to put the unit into **Sleep**, then release the button.

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/Prime3-23.jpg)

<br>-->

### BOOT button

Button(s)|Function
---|---
press and release BOOT|cycle between [information pages of the OLED display](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkIV#screen-pages)
press BOOT, keep holding then release|put the unit into **Sleep**<br><br><img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/Prime3-23.jpg" width="200">
BOOT with RESET|enter into Espressif Service Mode
BOOT short after RESET|enter into [bootloader](https://github.com/lyusupov/SoftRF/tree/master/software/firmware/binaries/ESP32S3/Bootloader) mode

<br>

### USER button

- **Text** view &nbsp;&nbsp; - cycle between aircraft info pages <sup>4</sup> <br>

<sup>4</sup> - applicable when more than one aircraft is received

<br>

## Screen pages

Even though the built-in OLED display is not bright enough to operate against direct sun light - it is still very useful as the system diagnostic tool.

There are four different screens available:
* [Radio](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkIII.-Screen-pages#radio)
* [Status](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkIII.-Screen-pages#status)
* [Text](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkIII.-Screen-pages#text)
* [Baro](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkIII.-Screen-pages#baro) <sup>5</sup>

<sup>5</sup> - 'Baro' page is not available when _( external )_ air pressure sensor is missing ;<br>

One can use [BOOT button](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkIII#boot-button-function) to switch between these screens.

The screens are better explained on [this page](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkIII.-Screen-pages).

<br>

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Prime3-5.jpg)|![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Prime3-6.jpg)|![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Prime3-2.jpg)
:---:|:---:|:---:
![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Prime3-7.jpg)||

<br>

## Serial port

There is an option to connect an external RS-232C device to UART pins of the LilyGO&#174; T-Beam 1W2 MCU.

Function|LilyGO&#174; T-Beam 1W2|RS-232 adapter
---|---|--
Ground|<p align="center">GND</p>|<p align="center">GND</p>
Power|<p align="center">3V3</p>|<p align="center">VCC</p>
**Tx**D|<p align="center">TXD</p>|<p align="center">**Rx**D</p>
**Rx**D|<p align="center">RXD</p>|<p align="center">**Tx**D</p>

**Signal levels**: 3.3 Volt<br>
**Connection settings**: 38400 bps, 8N1<br>

<br>

## Sensor

<img width="400" src="https://github.com/user-attachments/assets/c26faf1a-59a8-4a3d-ab7c-c8d94b0e1083" />

<br>
<br>

One can wire an external [I<sup>2</sup>C air pressure sensor](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkIV#optional) as follows:

### Sensor wiring

LilyGO&#174; T-Beam 1W2|BMP280
---|--- 
GND|<p align="center">GND</p>
3V3|<p align="center">VCC</p>
SDA|<p align="center">SDA</p> 
SCL|<p align="center">SCL</p> 

The sensor is to be detected at boot time:

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/ham-15.jpg)

<br>

One more OLED screen page is available when the sensor is active:

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Prime3-7.jpg)

> [!WARNING]  
> Reported pressure altitude value may deviate from true value at any time.

<br>

## Flight Recorder

**Prime Mark IV** is able to operate as a **Flight Recorder** ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg)

> [!IMPORTANT]
> [**Air pressure sensor**](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkIV#sensor) and **micro-SD card** are required for this function.<br>
>
> <img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/bom/bmp-280.jpg" width="252">
> <img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/bom/microSD.jpg" width="252">

<br>

<img src="https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Prime3-28.jpg" width="800">

<br>
<br>

For details, please, visit the [**Flight Recorder**](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkIII.-Flight-Recorder) ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg) page.

<br>

## Aircrafts database

The **Prime Edition Mark IV** is able to use internal flash memory storage to operate with 'Aircrafts Database' ( [OGN DDB](http://wiki.glidernet.org/ddb) ):

> [!IMPORTANT]
> For the time being, in order to use the database feature - one should [**build and install the SoftRF firmware binary**](https://github.com/lyusupov/SoftRF/tree/master/software/firmware/source#esp32) by him/herself.<br>

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Prime3-17.jpg)

For details, please, read this [**Aircrafts database** page](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkIII.-Aircrafts-database).

<br>

## Enclosure

<!--3MF / STL files of a 3D printable enclosure are available at these locations:-->
Since T-Beam 1W2 is a direct successor of 1W product - 
an enclosure  for the 1W will likely fit 1W2 as well with an exception of 2nd antenna connector.

One can 3D print any of two enclosures below then make a cut appropriate for 2nd antenna with a Dremel tool.

1) [**LilyGO T-Beam 1W Enclosure**](https://www.printables.com/model/1509835-t-beam-1w-enclosure)

<img src="https://media.printables.com/media/prints/1aeaf394-367c-4d17-907f-3f9fc2e6102f/images/11376716_b501a616-3955-4c27-be67-75b740a2c2b3_52d94af8-9c7a-44f8-82dc-b18bee05e050/thumbs/inside/1600x1200/jpg/tbeam_3d_components.webp" width="800">

<br>
<br>

2) [**LilyGO T-Beam 1W basic case**](https://www.printables.com/model/1625261-lilygo-t-beam-1w-basic-case)

<img src="https://media.printables.com/media/prints/9cc7a646-c930-4248-b052-66c01ebda746/images/12223453_69cc8e8b-02fc-4980-b7a7-b32d8b98c2cc_499b060f-ce58-44a1-bf48-24f90bce71e2/thumbs/inside/1600x1200/jpeg/img_4962.webp" width="600">

<br>

## Optional equipment

[**SkyView EZ**](https://github.com/lyusupov/SoftRF/wiki/SkyView-EZ) ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg) is a DIY companion device for **SoftRF Prime Mark IV**.

<p>&nbsp;&nbsp;&nbsp;<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/skyview-29-holder.jpg" height="296" width="243"></p>

<br>

[**SkyView Pico**](https://github.com/lyusupov/SoftRF/wiki/SkyView-Pico)

<p>&nbsp;&nbsp;&nbsp;<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/skyview-46.jpg" height="347" width="243"></p>

<br>

<br>

## Use of multiple SoftRF units

In this scenario we will operate
* [**Prime Edition Mark IV**](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkIV)&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg) with **ADS-B**&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg) radio protocol
* [**Prime Edition  Mark III**](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkIII) with **ADS-L** radio protocol

One can use SoftRF WebUI to select
* an appropriate radio protocol and 
* NMEA data output over built-in Bluetooth LE port

<img width="800" src="https://github.com/user-attachments/assets/df7b730e-db46-41b2-80d9-61cb1489371a" />

<br>
<br>

Connect each of the devices to XCSoar application.

![](https://github.com/lyusupov/SoftRF/blob/master/documents/images/duo-3.jpg)

<br>

The picture below indicates that two proper NMEA flows are accepted by XCSoar as valid data sources

![](https://github.com/lyusupov/SoftRF/blob/master/documents/images/duo-4.jpg)

The radar screen is able to show air traffic that comes over two different radio protocols

<img width="600" src="https://github.com/user-attachments/assets/87ad771c-e039-462b-b6ac-c9b8cf4b0bd2" />

<br>
<br>
<br>

## ADS-B Troubleshooting

One can access to **Prime Mark IV** "raw" ADS-B air traffic data by means of the WebUI.<br>
Open this URL up in a browser: http://192.168.1.1/modes

<br>
<img width="600" src="https://github.com/user-attachments/assets/4afc0fe1-25be-40a0-ba7e-a63998415079" />

<br>
<br>

## Additional information on T-Beam 1W2 board

1. [LilyGO&#174; product info](https://lilygo.cc/en-us/products/t-beam-1w2)
2. Schematics: [V1.1](https://github.com/Xinyuan-LilyGO/LilyGo-LoRa-Series/blob/master/schematic/T-Beam_1W_V1.1.pdf)&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg)
3. [LilyGO&#174; GitHub](https://github.com/Xinyuan-LilyGO/LilyGo-LoRa-Series)
