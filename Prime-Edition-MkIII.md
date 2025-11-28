![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Prime3-4.jpg)

* [Compatibility](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkIII#compatibility-1)
* [Certificates](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkIII#certificates) ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg)
* [Supreme vs Classic](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkIII#supreme-vs-classic)
* [Air pressure option](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkIII#air-pressure-option)
* [Disclaimer](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkIII#disclaimer)
* [Bill of materials](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkIII#bill-of-materials)
    * [Required](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkIII#required)
    * [Recommended](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkIII#recommended)
    * [Optional](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkIII#optional)
* [Quick start](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkIII#quick-start)
* [Settings](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkIII#settings)
* [Hardware components](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkIII#hardware-components)
* [GNSS receiver](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkIII#gnss-receiver)
* [Buttons](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkIII#buttons)
* [Screen pages](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkIII#screen-pages)
* [LEDs](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkIII#leds)
* [Serial port](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkIII#serial-port)
* [Aircrafts database](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkIII#aircrafts-database)
* [Flight Recorder](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkIII#flight-recorder) ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg)
* [Enclosure](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkIII#enclosure)&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/updated-icon.gif)
* [Battery life](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkIII#battery-life)
* [Optional equipment](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkIII#optional-equipment)
* [Useful links](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkIII#additional-information-on-t-beam-supreme-board) 
* [Upgrade of sub-1GHz radio with most recent **Semtech LR1121**](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkIII#upgrade-of-sub-1ghz-radio-with-most-recent-semtech-lr1121) ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg)

<br>

**Prime Edition Mark III** is a direct successor of SoftRF [**Prime Edition Mark II**](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkII).

It is supposed to require minimal skills from a builder to begin with and gives an opportunity to evaluate if the SoftRF technology is appropriate for your needs.<br>

**Prime Edition Mark III** is based upon a partner's hardware - [**LilyGO&#174; T-Beam S<!--<sup>3</sup>-->upreme**](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkIII#bill-of-materials) board, which is available for direct purchase from manufacturer at more or less reasonable price.

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Prime3-24.png)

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

## Certificates

Effective from August 20 of year 2024 the **LilyGO T-Beam Supreme** has the following certificate of compliance :

* (US) FCC ID : [**2ASYE-T-BEAM-S3**](https://fccid.io/2ASYE-T-BEAM-S3)

and effective from August 21 of year 2024 the product has these certificates as well :

* (EU) CE : [**EMC**](https://cdn.shopify.com/s/files/1/0617/7190/7253/files/CE-EMC__compressed.pdf?v=1725589418) , [**RED**](https://cdn.shopify.com/s/files/1/0617/7190/7253/files/CE-RF__compressed.pdf?v=1725589418)

## Supreme vs Classic

These are the pictures of a T-Beam [**Classic**](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkII) and T-Beam **Supreme**, side by side.

### Front view

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Prime3-11.jpg)

<br>

### Rear view

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Prime3-18.jpg)

<br>

T-Beam|[Classic](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkII)|Supreme|
---|---|---
First appearance|2018|**2023**
SoC|ESP32|ESP32-**S3**
LF clock source||**`32K XTAL`**
Flash memory|4 MB|**`8 MB`**
PSRAM|8 MB|8 MB
Wi-Fi|802.11 b/g/n|802.11 b/g/n
Bluetooth|4.2 **`Classic`** and LE|5 LE only
sub-1GHz radio|SX1276 or SX1262|SX1262 or **LR1121** ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg)
PMU|AXP192|**`AXP2101`**
Battery|18650 Li-Ion|18650 Li-Ion
GNSS|Ublox NEO-6 or NEO-8|**`Ublox M10`** or Quectel L76K
Display|optional 0.96" OLED|built-in **`1.3" OLED`**
USB||**`2.0 FS`**<br>**`Client/Host`**
Air pressure sensor||**`BME280`** <sup>2</sup>
IMU||**`QMI8658`**
Magnetometer||**`QMC6310`**
RTC||**`PCF8563`**
Card||**`micro-SD`** _(SPI only)_

<sup>2</sup> - some of the LilyGO&#174; T-Beam product variants may not have the pressure sensor. If you need it - make sure that the option is selected in your order.

## Air pressure option

SoftRF operates with [Pressure Altitude](https://en.wikipedia.org/wiki/Pressure_altitude) that belongs to the [International Standard Atmosphere (ISA)](https://en.wikipedia.org/wiki/International_Standard_Atmosphere) definition.

The values from (optional) Bosch air pressure sensor are in use for:
1) reporting of your aircraft climb or descent rate over radio. So other traffic will be able to anticipate convergence with you and make an avoidance maneuver well in advance ; <sup>3</sup>
2) reporting of your aircraft Pressure Altitude and climb/descent rate over NMEA or GDL90 data protocols to an application software connected to your **Prime MkIII**, such as: **XCSoar**, **LK8000**, **ForeFlight**, **Avare**, **SkyDemon**, etc... ;
3) reporting of your aircraft Pressure Altitude on the [Baro](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkIII.-Screen-pages#baro) screen. This value can be used as the altitude backup source when your primary instrument is inoperative ;
4) reporting of the atmosphere pressure value on the [Baro](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkIII.-Screen-pages#baro) screen. You can monitor it while on the ground to anticipate any upcoming weather change. 

Is it a lot? Probably, not much...<br>
However, the sensor option costs only a fraction of the **T-Beam** full price. It is up to you to decide - does this option has a worth for you or it does not.

<sup>3</sup> - some of the radio protocols do not support climb/descent rate reporting.<br>

## Disclaimer

SoftRF firmware for Prime Edition Mark III is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.

Author of SoftRF firmware:
- will reject any hardware related claims associated with TTGO T-Beam board. Ask for support from seller or manufacturer ;
- reserves the right to suspend or terminate support of TTGO T-Beam in the firmware at any time.

For the time being ( Feb '23 ) there were **no** critical hardware issues reported for current version of the T-Beam board. However things my change over the time...<br>
If you have issues with bringing up your new T-Beam or just not happy with the board - be prepared to execute your Purchase Protection plan.

## Bill of materials

### Required

Number|Part|Qty|Picture|Source
---|---|---|---|--- 
1|LilyGO&#174;<br>T-Beam Supreme<br>V3.0&nbsp;<sup>4</sup>&nbsp;<sup>5</sup>|1|<img src="https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Prime3-24.png" height="350" width="352">|with SX1262 radio:<br>[AliExpress 1](https://s.click.aliexpress.com/e/_DEx7Lyb)&nbsp;[2](https://aliexpress.ru/item/1005005418286231.html)&nbsp;[3](https://s.click.aliexpress.com/e/_DExCX4d)<br>[Banggood](https://www.banggood.com/custlink/G335SCvpOS)<br>[LilyGO&nbsp;Store](https://www.lilygo.cc/products/softrf-t-beamsupreme)<br>[Alibaba](https://www.alibaba.com/product-detail/LILYGO-SoftRF-T-BeamSUPREME-ESP32-S3_1600812662655.html)<br>[Taobao](https://www.taobao.com/list/item/736627056829.htm)<br>with **LR1121**![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg) radio:<br>[AliExpress 1](https://s.click.aliexpress.com/e/_DEx7Lyb)&nbsp;[2](https://aliexpress.ru/item/1005005418286231.html)&nbsp;[3](https://s.click.aliexpress.com/e/_DExCX4d)<br>

<sup>4</sup> - **868 MHz** variant is applicable for these world regions: **EU**, **RU**, **NZ**, **SA**, **IN** ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **915 MHz** - **US**, **CA**, **AU**, **IL**, **KR** ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **433 MHz** - **CN** .<br>
<sup>5</sup> - avoid purchasing of the **T-Beam Supreme** with pre-installed '_Meshtastic_' unless you want to [install the **SoftRF** firmware](https://github.com/lyusupov/SoftRF/blob/master/software/firmware/binaries/README.md#esp32-s3) by yourself.<br>

### Recommended

Number|Part|Qty|Picture|Source
---|---|---|---|---
2|Antenna <br>868 MHz <sup>4</sup>|1|![](https://github.com/lyusupov/SoftRF/blob/master/documents/images/bom/ant1.jpg)|[EBay](http://www.ebay.com/itm/868mhz-antenna-868-mhz-WHIP-ANTENNA-Ham-Radio-long-range-transceiver-RF-Solution-/262595176897)<br>[AliExpress 1](https://www.aliexpress.com/item/868MHz-whip-wireless-antenna-RF-Solution-antenna-SMA-Male-1pcs/32811207766.html)&nbsp;[2](https://www.aliexpress.com/item/Antenna-868-Mhz-3dbi-Rubber-antenna-with-SMA-Plug-straight-connector/1553321879.html)  
3|Samsung 18650 Li-Ion battery|1|![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/bom/samsung-18650.jpg)|[AliExpress 1](https://s.click.aliexpress.com/e/_Dc8jqVL)&nbsp;[2](https://www.aliexpress.com/item/1005002767974484.html)&nbsp;[3](https://www.aliexpress.com/item/1005004257157381.html)
4|micro SD card|1|<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/bom/microSD.jpg" height="188" width="252">|[AliExpress](https://s.click.aliexpress.com/e/_DEFhJuh)

<sup>4</sup> - **868 MHz** variant is applicable for these world regions: **EU**, **RU**, **NZ**, **SA**, **IN** ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **915 MHz** - **US**, **CA**, **AU**, **IL**, **KR** ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **433 MHz** - **CN** .<br>
<br>

### Optional

When wired RS232 connection to some legacy NMEA or GDL90 equipment is necessary - one may consider to use this type of adapters.<br>

<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/bom/max3232.jpg" height="260" width="300">

<br>
<br>

It was also mentioned above that the new T-Beam is a Bluetooth **LE only** device. To maintain compatibility with:
* old Android _(4.2 or less)_ smartphones/tablets
* [Naviter Oudie](https://github.com/ivonovak/SoftRF-Naviter-Oudie)

one may consider to purchase an HC-05 Bluetooth **Classic** module as well.<br>

<br>

Number|Part|Qty|Picture|Source
---|---|---|---|---
5|DuPont 4pin 1mm to 2.54mm adapter cable|1|![](https://github.com/lyusupov/SoftRF/blob/master/documents/images/bom/4ph1mm254mm.jpg)|[AliExpress](https://s.click.aliexpress.com/e/_DksASpH)
6|MAX3232 RS232<br>TTL adapter|1|<img src="https://github.com/lyusupov/SoftRF/blob/master/documents/images/bom/max3232.jpg" height="260" width="300">|[AliExpress](https://www.aliexpress.com/item/-/32968604067.html)
7|Bluetooth<br>HC-05|1|<img src="https://github.com/lyusupov/SoftRF/blob/master/documents/images/bom/hc05.jpg" width="300">|[AliExpress](https://www.aliexpress.com/item/-/32995406065.html)
<br>

## Quick start

Use [these instructions](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkIII.-Quick-start) to start operating with your delivered **Prime MkIII** board.

## Settings

Description of Web UI settings is located [here](https://github.com/lyusupov/SoftRF/wiki/Settings).

## Hardware components

SoftRF **Prime Mark III** is an assembly of three major components:
* LilyGO&#174; T-Beam Supreme V3.x Main board ;
* LilyGO&#174; T-Beam S3 Core V3.x board ;
* an acrylic chassis.

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/Prime3-14.jpg)

## GNSS receiver

The T-Beam Core board is supplied with either:
* the world superior Ublox MAX-M10S GNSS module or
* a budget Quectel L76K GNSS module.

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/Prime3-13.jpg)

<br>

<img src="https://raw.githubusercontent.com/Xinyuan-LilyGO/LilyGo-LoRa-Series/5574d3acb611c04adfbc57e613400dca64d3648b/assets/image/GPS_EN.jpg" width="800">

<br>
<br>

One may see the GNSS receiver model on a WebUI page:

<br>

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/Prime3-19.jpg)

<br>

> [!TIP]
> 'Time-To-First-Fix' is the best when the 18650 battery is connected. If it is not - be ready for the GNSS subsystem to execute 'Cold Start' every time you supply power to the T-Beam from an external source.

One may try [**this page**](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkIII.-GNSS-troubleshooting) out **to troubleshoot** the GNSS related issues if any.

<br>

## Buttons

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/Prime3-10.jpg)

### Power (PWR) button function

When unit is **Off**:<br>
- press, wait then release Power button to turn the unit **On**.

When unit is **On**:<br>
- press and release Power button to scroll onto next OLED information page, or
- press and keep holding Power button _(until the the OFF message will appear on the OLED)_ to turn the unit **Off**, then release the button.

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/Prime3-23.jpg)

<br>

To enforce power **Off** for the device at any time - press and keep holding the Power button for **more than 6 seconds**. This event will be handled directly at the T-Beam Supreme hardware level _(AXP2101 PMU silicon)_. 

<br>

### BOOT button function

Button(s)|Function
---|---
BOOT|cycle between aircraft info pages in [OLED Text](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkIII.-Screen-pages#text) screen
BOOT with RESET|enter into Espressif Service Mode
BOOT short after RESET|enter into [bootloader](https://github.com/lyusupov/SoftRF/tree/master/software/firmware/binaries/ESP32S3/Bootloader) mode

<br>

## Screen pages

Even though the built-in OLED display is not bright enough to operate against direct sun light - it is still very useful as the system diagnostic tool.

There are five different screens available:
* [Radio](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkIII.-Screen-pages#radio)
* [Status](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkIII.-Screen-pages#status)
* [Text](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkIII.-Screen-pages#text)
* [Baro](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkIII.-Screen-pages#baro) <sup>6</sup>
* [G load](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkIII.-Screen-pages#g-load)

<sup>6</sup> - 'Baro' page is not available when the air pressure sensor is missing ;<br>

One can use [Power button](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkIII#power-pwr-button-function) to switch between these screens.

The screens are better explained on [this page](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkIII.-Screen-pages).

<br>

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Prime3-5.jpg)|![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Prime3-6.jpg)|![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Prime3-2.jpg)
:---:|:---:|:---:
![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Prime3-7.jpg)|![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Prime3-8.jpg)|

<br>

## LEDs

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/Prime3-12.jpg)

System LED|Power status
---|---
ON|Supply power is ON and good
OFF|Supply power is OFF
Flashing|Low battery voltage

**User LED** flashes when built-in GNSS module has proper satellites fix.<br>

## Serial port

3.3 Volt logic serial data is available on 
* a dedicated  port _(1 mm spacing)_ or
* the pin header _(2.54 mm spacing)_

<br>

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/Prime3-21.jpg)

One can use the WebUI [Settings page](https://github.com/lyusupov/SoftRF/wiki/Settings#nmea-output) to redirect NMEA/GDL90/D1090 output onto the Serial port/pins.

Parts from ['optional' BoM list](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkIII#optional) can be used to build the following adapters:

### Bluetooth SPP adapter

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/Prime3-30.jpg)

<br>

Use the [**HC-05 Wiki**](https://wiki.iteadstudio.com/Serial_Port_Bluetooth_Module_(Master/Slave)_:_HC-05) page to configure the Bluetooth module prior to it's first use.

<br>

### RS232 adapter

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/Prime3-31.jpg)

<br>

## Aircrafts database

The **Prime Edition Mark III** is able to use internal flash memory storage to operate with 'Aircrafts Database' ( [OGN DDB](http://wiki.glidernet.org/ddb) ):

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Prime3-17.jpg)

For details, please, read this [**Aircrafts database** page](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkIII.-Aircrafts-database).

<br>

## Flight Recorder

[**Release 1.4**](https://github.com/lyusupov/SoftRF/releases/tag/1.4) version of the [**SoftRF**](https://github.com/lyusupov/SoftRF) firmware for **Prime Mark III** has a new **Flight Recorder** ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg) feature.<br>

<br>

<img src="https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Prime3-28.jpg" width="800">

<br>
<br>

For details, please, read the [**Flight Recorder**](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkIII.-Flight-Recorder) ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg) page.

<br>

## Enclosure

There are few options for the enclosure to choose from:

1) **Making a Case for the Lilygo T-Beam SUPREME V3.0** [video on YouTube](https://www.youtube.com/watch?v=-4vdjDpvhfU). The design [files on Thingiverse](https://www.thingiverse.com/thing:6490662).

[<img src="https://img.youtube.com/vi/-4vdjDpvhfU/maxresdefault.jpg" width="800">](https://www.youtube.com/watch?v=-4vdjDpvhfU)

<br>

2) a [shell **designed by LilyGO**](https://github.com/Xinyuan-LilyGO/LilyGo-LoRa-Series/raw/refs/heads/master/dimensions/T-Beam-Supreme-Shell.7z)

<br>

<img src="https://raw.githubusercontent.com/Xinyuan-LilyGO/LilyGo-LoRa-Series/refs/heads/master/dimensions/images/T-Beam-Supreme-Shell.png" width="800">

<br>
<br>

3) 3MF files of one more 3D printable enclosure are available [at this location](https://www.printables.com/model/565428-lilygo-ttgo-t-beam-supreme-case).

<br>

<img src="https://media.printables.com/media/prints/565428/images/4528116_5654e232-f9f8-4934-897a-14975e26a758/thumbs/inside/1600x1200/png/t-beam_supreme_meshtastic_honeycomb.webp" width="800">

<br>

## Battery life

Approximate current consumption from 3.7 Volt battery:

T-Beam variant|Ublox M10|Quectel L76K
---|---|--- 
Active mode|<p align="center">105 mA</p>|<p align="center">120 mA</p>
Power off|<p align="center">30-40 uA</p>|<p align="center">30-40 uA</p> 

Operating time from a full charge depends on your actual battery capacity.

When battery charge level is getting low - the [**System LED**](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkIII#leds) will start flashing to indicate that charging is necessary.<br>
When battery charge level is almost "zero" - the system will indicate "**LOW BAT**" message on OLED display for a few seconds then will turn power off completely.

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/Prime3-29.jpg)

<br>

## Optional equipment

[**SkyView EZ**](https://github.com/lyusupov/SoftRF/wiki/SkyView-EZ) ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg) is a DIY companion device for **SoftRF Prime Mark III**.

<p>&nbsp;&nbsp;&nbsp;<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/skyview-29-holder.jpg" height="296" width="243"></p>

<br>

[**SkyView Pico**](https://github.com/lyusupov/SoftRF/wiki/SkyView-Pico)&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg)

<p>&nbsp;&nbsp;&nbsp;<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/skyview-46.jpg" height="347" width="243"></p>

<br>

## Additional information on T-Beam Supreme board

1. [LilyGO&#174; product info](https://www.lilygo.cc/products/softrf-t-beamsupreme)
2. Schematics: [V3.0](https://github.com/Xinyuan-LilyGO/LilyGo-LoRa-Series/blob/master/schematic/LilyGo_T-BeamS3Supreme.pdf)&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg)
3. [LilyGO&#174; GitHub](https://github.com/Xinyuan-LilyGO/LilyGo-LoRa-Series)
4. [LilyGO&#174; PCB&A video](https://video01.alibaba.com/vod-icbu/4f4e1c368ac918af/a5e5d17e3fd1260d/20230311_561e402a11753bcd_400401176153_mp4_264_hd_unlimit_taobao.mp4)&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg)
5. Bootloader: [binary](https://github.com/lyusupov/SoftRF/tree/master/software/firmware/binaries/ESP32S3/Bootloader) , [source code](https://github.com/lyusupov/tinyuf2/)
6. [u-blox MAX-M10S datasheet](https://content.u-blox.com/sites/default/files/MAX-M10S_DataSheet_UBX-20035208.pdf)
7. [Quectel L76K GNSS Protocol Specification](https://www.waveshare.net/w/upload/d/dd/Quectel_L76K_GNSS_Protocol_Specification_V1.1.pdf)
8. Articles:
    * [LinuxGizmos](https://linuxgizmos.com/new-esp32-dev-kit-equipped-with-6-axis-imu-1-3-oled-and-flexible-wireless-connectivity/) 
    * [ELECTRONICS LAB](https://www.electronics-lab.com/lilygo-softrf-t-beamsupreme/)

## Upgrade of sub-1GHz radio with most recent Semtech LR1121

The upgrade is now possible by obtaining this new **LilyGO T-Beam LR1121 Core** ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg) board then installing it into the **Supreme** base by yourself.

> [!TIP]
> The item pictured below has been delivered from [**LilyGO Store**](https://lilygo.cc/) ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg)<br>
> 868 MHz version of the product is [available on **AliExpress**](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkIII/_edit#required) ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg)

<br>

<img src="https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Prime3-33.jpg" width="800">

<br>
<br>

This Core is basically the same as before but it contains an [HPDTeK HPD-16E](https://www.hpdtek.cn/productinfo/3501934.html) _( LR1121 based )_ module instead.<br>
The module is branded by LilyGO as **T-LR1121** product and it is mostly  pin compatible with previous HPDTeK HPD-16A _( SX1262 based )_ one.<br>

Datasheet: [**HPD16E V1.1**](https://github.com/Xinyuan-LilyGO/T-Display-S3-Pro-MVSRLora/blob/main/information/HPD16E_Series_V0.1_20230913.pdf) ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg)

Here is a little bit closer look on the LR1121 Core board -

<br>

<img src="https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Prime3-34.jpg" width="800">

<br>
<br>

The radio has been initialized by SoftRF firmware and is able to transmit and receive.

<br>

<img src="https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Prime3-36.jpg" width="600">

<br>
<br>
