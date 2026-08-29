![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/Badge-31.jpg)

<br>
<br>

* [What's new in T-Echo Plus](https://github.com/lyusupov/SoftRF/wiki/Badge-Edition#whats-new-in-t-echo-plus-) ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg)
* [Compatibility](https://github.com/lyusupov/SoftRF/wiki/Badge-Edition#compatibility-3)
* [Certificates](https://github.com/lyusupov/SoftRF/wiki/Badge-Edition#certificates)
* [Operating range](https://github.com/lyusupov/SoftRF/wiki/Badge-Edition#operating-range)
* [Antenna](https://github.com/lyusupov/SoftRF/wiki/Badge-Edition#antenna)
* [Screen pages](https://github.com/lyusupov/SoftRF/wiki/Badge-Edition#screen-pages)
* [Air pressure option](https://github.com/lyusupov/SoftRF/wiki/Badge-Edition#air-pressure-option)
* [Comparison with Prime Edition MkII](https://github.com/lyusupov/SoftRF/wiki/Badge-Edition#comparison-with-prime-edition-mkii)
* [Disclaimer](https://github.com/lyusupov/SoftRF/wiki/Badge-Edition#disclaimer)
* [Bill of materials](https://github.com/lyusupov/SoftRF/wiki/Badge-Edition#bill-of-materials)
    * [Required](https://github.com/lyusupov/SoftRF/wiki/Badge-Edition#required)
    * [Recommended](https://github.com/lyusupov/SoftRF/wiki/Badge-Edition#recommended)
    * [Optional](https://github.com/lyusupov/SoftRF/wiki/Badge-Edition#optional)&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/updated-icon.gif)
* [Quick start](https://github.com/lyusupov/SoftRF/wiki/Badge-Edition#quick-start)
* [Settings](https://github.com/lyusupov/SoftRF/wiki/Badge-Edition#settings)
* [Enclosure](https://github.com/lyusupov/SoftRF/wiki/Badge-Edition#enclosure)
* [Buttons](https://github.com/lyusupov/SoftRF/wiki/Badge-Edition#buttons)
* [LEDs](https://github.com/lyusupov/SoftRF/wiki/Badge-Edition#leds)
* [Bluetooth LE](https://github.com/lyusupov/SoftRF/wiki/Badge-Edition#bluetooth-le)
* [Two seater](https://github.com/lyusupov/SoftRF/wiki/Badge-Edition#two-seater)
* [Aircrafts database](https://github.com/lyusupov/SoftRF/wiki/Badge-Edition#aircrafts-database)
* [Battery life](https://github.com/lyusupov/SoftRF/wiki/Badge-Edition#battery-life)
* [Display care](https://github.com/lyusupov/SoftRF/wiki/Badge-Edition#display-care)
* [Expansion module](https://github.com/lyusupov/SoftRF/wiki/Badge-Edition#expansion-module) ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg)
* [Optional equipment](https://github.com/lyusupov/SoftRF/wiki/Badge-Edition#optional-equipment)
* [Links](https://github.com/lyusupov/SoftRF/wiki/Badge-Edition#additional-information-on-t-echo-board)
* [Upgrade of sub-1GHz radio with most recent **Semtech LR1121**](https://github.com/lyusupov/SoftRF/wiki/Badge-Edition#upgrade-of-sub-1ghz-radio-with-most-recent-semtech-lr1121) ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg)

**Badge Edition** is a variant of [SoftRF](https://github.com/lyusupov/SoftRF) DIY GA proximity awareness device been implemented in a small, lightweight board form factor.

The **Badge** is a synergy of two leading edge technologies in one miniature unit:
1) [**SoftRF**](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkII) advanced radio, GNSS and air traffic processing core with data stream output, and
2) [**SkyView**](https://github.com/lyusupov/SoftRF/wiki/SkyView-EZ) air traffic visualization engine for an e-Paper display.  

It is supposed to require minimal skills from a builder to begin with and gives an opportunity to evaluate if the SoftRF technology is appropriate for your needs.<br>
<br>
The **Badge** is based upon a partner's hardware - [**LilyGO&#174; T-Echo**](https://github.com/lyusupov/SoftRF/wiki/Badge-Edition#required) board, which is available for direct purchase from manufacturer at more or less reasonable price (50+ USD).<br>

<!--![](https://github.com/lyusupov/SoftRF/blob/master/documents/images/bom/t-echo-3.jpg)-->
![](https://user-images.githubusercontent.com/5849637/149492017-2e44c8ef-4e5a-4792-9c5b-416dabea61e1.jpg)
<!-- <img src="https://user-images.githubusercontent.com/5849637/128589692-65be8b4f-a426-43bf-af70-daf7f0acbe9b.png" width="500" height="451"> -->
<br>

<!-- &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://github.com/lyusupov/SoftRF/blob/master/documents/images/bom/CubeCell-GPS.jpg" width="400" height="208"> -->

**T-Echo** is:
* a multipurpose ,
* DIY-friendly ,
* low power ,
* lightweight

\- LoRaWAN GNSS assets tracker board.<br>
<br>
The **T-Echo** is an example of cutting edge technology. It contains:
* Nordic nRF52840 Low Power MCU ;
* Semtech SX1262 Long Range Low Power RF Transceiver **with TCXO** clock source ;
* Quectel L76K Low Power GNSS (GPS/GLONASS/BD) Receiver module ;
* GooDisplay® 1.54" SPI e-Paper display with backlight;
* Macronix MX25R1635F or Zetta ZD25WQ16B 2 Mbytes QSPI flash memory storage ;
* Bosch BME280 I<sup>2</sup>C Humidity and Pressure Sensor <sup>1</sup> ;
* _optional_ TDK InvenSense MPU-9250 Inertial Measurement Unit <sup>2</sup>

<sup>1</sup> - some of the LilyGO&#174; T-Echo product variants may not have the pressure sensor. If you need it - make sure that the option is selected in your order ;<br>
<sup>2</sup> - InvenSense MPU-9250 is a part of [**Expansion module**](https://github.com/lyusupov/SoftRF/wiki/Badge-Edition#expansion-module) ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg)<br>
<br>

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Badge-48.jpg)

<br>

Effective from June of year 2021 the **LilyGO&#174;** manufacturer has started to ship the **T-Echo** board with SoftRF firmware been pre-installed **by default**.

<br>

## What's new in T-Echo Plus ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg)

In Fall of year 2025 the LilyGO company has released an improved variant of this device named **T-Echo Plus**.

This is a picture of **T-Echo**&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg) and **T-Echo Plus**&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg), side by side.

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Badge-58.jpg)

<br>

Model|T-Echo&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg)|T-Echo Plus&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg)
---|---|---
First appearance|2021|2025
Manufacturer|LilyGO|LilyGO
SoC|Nordic nRF52840|Nordic nRF52840
QSPI flash memory|2 MB|2 MB
sub-1GHz radio|Semtech SX1262|Semtech SX1262
sub-1GHz antenna|6 cm, external, SMA|**17 cm**&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg) external, SMA
NFC antenna|internal, PCB|internal, PCB
Battery|Li-Ion 850 mAh|Li-Ion **2400 mA**h&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg)
GNSS receiver|HZM AT6558|HZM AT6558
Display|1.54" e-Paper with backlight|1.54" e-Paper with backlight
USB|2.0 device|2.0 device
Buzzer||1 pc.&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg)
Haptic motor||1 pc.&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg) driven by<br>Texas Instruments DRV2605
Sensors|touch<br>air pressure Bosch BME280&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg)<br>_optional_ TDK MPU-9250 IMU<br>_optional_ [TDK ICM-20948 IMU](https://lilygo.cc/products/t-icm-20948)<br>_optional_ [Bosch &nbsp;&nbsp; BHI260 IMU](https://lilygo.cc/products/t-bhi260ap)|touch<br>_built-in_ [**Bosch BHI260 IMU**](https://lilygo.cc/products/t-bhi260ap)&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg)<br><br><br><br>
Expansion|_optional_ [power and GPIO adapter](https://github.com/lyusupov/SoftRF/wiki/Badge-Edition.-Expansion-module)|_**built-in**_ [power and GPIO adapter](https://github.com/lyusupov/SoftRF/wiki/Badge-Edition.-Expansion-module)<br>IIC bus port with power supply&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg)
Price|45+ USD|65+ USD

<br>

Below is a picture of electric components located inside the **T-Echo PLus**&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg).<br>

One may see _( right side of the picture )_ that **the PCB design of this device is exactly the same** as the earlier made **T-Echo** &nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg) product has.<br>
It makes **T-Echo PLus**&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg) design being binary compatible with all the SoftRF firmware revisions targeted for a regular **T-Echo**&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg) .<br>

> [!TIP]  
> **LilyGO&#174; T-Echo Plus** ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg) is the best supported by recent SoftRF [**Release 1.8**](https://github.com/lyusupov/SoftRF/releases/tag/1.8) ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg) .

**The main difference is an expansion module** _( left side of the picture )_ that is connected to the motherboard by means of:
* an FPC cable and
* red & black battery wires.

<br>

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Badge-63.jpg)

<br>

One can see more of **T-Echo Plus**&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg) pictures on [**a separate wiki page**](https://github.com/lyusupov/SoftRF/wiki/T%E2%80%90Echo-Plus).

<br>

## Compatibility <sup>3</sup>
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

<sup>3</sup> - it is necessary for a reader to feel the difference between statement "**compatible**"
and statement "**fully compatible**".<br>
&nbsp;&nbsp;&nbsp;&nbsp; SoftRF implements only a reasonable minimum of the protocols specs.
No "bells and whistles" so far.

## Certificates

Effective from November 16th of year 2022 the **LilyGO T-Echo** has the following certificate of compliance :

* (US) FCC ID : [2ASYE-T-ECHO](https://fccid.io/2ASYE-T-ECHO)

and effective from November 18th of year 2022 the product has this certificate as well :

* (EU) CE : [ATTESTATION OF CONFORMITY](https://cdn.shopify.com/s/files/1/0617/7190/7253/files/T-ECHO-CE.pdf?v=1678678124)

## Operating range

Operating range of any radio device varies greatly of numerous factors, such as:
* obstructions
* local RF noise and reflection levels
* frequency band and modulation type
* type and quality of antenna (and ground plane) circuit(s) <sup>4</sup>
* transmit power level
* weather<br>
&nbsp; and many others...<br>

<sup>4</sup> - due to a small size of the **T-Echo** with 'stock' antenna - it definitely needs a proper ground plane component to achieve an appropriate performance with FSK radio protocols, such as 'Air V7', OGNTP and P3I. You may also think about a 'T-style' or 'Whip' (20 cm) dipole antennas from the [Optional](https://github.com/lyusupov/SoftRF/wiki/Badge-Edition#optional) list when deployment of the ground plane is not feasible.

This is an example of the **Badge** practical range flight test that has been taken at the following conditions:
* 'stock' 868 MHz antenna is in use
* **FANET** (LoRa SF7 BW250 CR5) radio protocol
* 14 dBm (25mW) transmit power level (**EU** legal limit)

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/Badge-28.jpg)

## Antenna

This is a picture of 'stock' 868 MHz antenna SWR parameter _(presented by the antenna supplier)_.

<br>

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/t-echo-ant-1.jpg)

<br>

<!--
And this picture was taken with amateur quality N1201SA antenna analyzer.

<br>

<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/t-echo-ant-2.jpg" width="600" height="713">
-->

## Screen pages

There are six different screens available:
* [Radar](https://github.com/lyusupov/SoftRF/wiki/Badge-Edition.-Screen-pages#radar)
* [Text](https://github.com/lyusupov/SoftRF/wiki/Badge-Edition.-Screen-pages#text)
* [Status](https://github.com/lyusupov/SoftRF/wiki/Badge-Edition.-Screen-pages#status)
* [Baro](https://github.com/lyusupov/SoftRF/wiki/Badge-Edition.-Screen-pages#baro) <sup>5</sup>
* [UTC Clock](https://github.com/lyusupov/SoftRF/wiki/Badge-Edition.-Screen-pages#utc-clock)
* [G load](https://github.com/lyusupov/SoftRF/wiki/Badge-Edition.-Screen-pages#g-load) <sup>6</sup>

<sup>5</sup> - 'Baro' page is not available when the air pressure sensor is missing ;<br>
<sup>6</sup> - 'G-load' page is not available when IMU sensor is missing.<br>

You can use [Mode button](https://github.com/lyusupov/SoftRF/wiki/Badge-Edition#mode-button-function) to switch between these screens.

The screens are better explained on [this page](https://github.com/lyusupov/SoftRF/wiki/Badge-Edition.-Screen-pages).

<br>

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Badge-5.jpg)|![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Badge-6.jpg)|![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Badge-8.jpg)
:---:|:---:|:---:
![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Badge-16.jpg)|![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Badge-7.jpg)|![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Badge-52.jpg)

<br>

## Air pressure option

SoftRF operates with [Pressure Altitude](https://en.wikipedia.org/wiki/Pressure_altitude) that belongs to the [International Standard Atmosphere (ISA)](https://en.wikipedia.org/wiki/International_Standard_Atmosphere) definition.

The values from (optional) Bosch air pressure sensor are in use for:
1) reporting of your aircraft climb or descent rate over radio. So other traffic will be able to anticipate convergence with you and make an avoidance maneuver well in advance ; <sup>7</sup>
2) reporting of your aircraft Pressure Altitude and climb/descent rate over NMEA or GDL90 data protocols to an application software connected to your **Badge**, such as: **XCSoar**, **LK8000**, **ForeFlight**, **Avare**, **SkyDemon**, etc... ;
3) reporting of your aircraft Pressure Altitude on the [Baro](https://github.com/lyusupov/SoftRF/wiki/Badge-Edition.-Screen-pages#baro) screen. This value can be used as the altitude backup source when your primary instrument is inoperative ;
4) reporting of the atmosphere pressure value on the [Baro](https://github.com/lyusupov/SoftRF/wiki/Badge-Edition.-Screen-pages#baro) screen. You can monitor it while on the ground to anticipate any upcoming weather change. 

Is it a lot? Probably, not much...<br>
However, the sensor option costs only a fraction of the **T-Echo** full price. It is up to you to decide - does this option has a worth for you or it does not.

One can also add BMP280 air pressure sensor into the **T-Echo** device by means of this new [**Expansion module**](https://github.com/lyusupov/SoftRF/wiki/Badge-Edition#expansion-module) ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg)

<sup>7</sup> - some of the radio protocols do not support climb/descent rate reporting.<br>

## Comparison with [Prime Edition MkII](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkII)

<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/Badge-20.jpg" height="296" width="400">

## Disclaimer

SoftRF firmware for Badge Edition is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  

In general a lot of Chinese DIY electronics manufacturers are known to behave this way:
* sometimes they may not apply necessary **Q.C.** before releasing of a product from factory ;
* they may arbitrary change schematics and electronic components from one batch to the next one.

Author of SoftRF firmware:
* will reject any hardware related claims associated with LilyGO&#174; T-Echo board. Ask for support from seller or manufacturer ;
* reserves the right to suspend or terminate support of LilyGO&#174; T-Echo in the firmware at any time.

For the time being ( Apr'21 ) there were **no** critical hardware issues reported for current version of the T-Echo board. However things my change over the time...<br>
If you have issues with bringing up your new LilyGO&#174; T-Echo or just not happy with the board - be prepared to execute your Purchase Protection plan.

## Bill of materials

### Required

Number|Part|Qty|Picture|Source
---|---|---|---|--- 
1a|LilyGO&#174;<br>T-Echo<br><sup>8</sup>&nbsp;<sup>9</sup>&nbsp;<sup>10</sup>|1|![](https://lilygo.cc/cdn/shop/products/T-ECHO_3.jpg)|[AliExpress 1](https://s.click.aliexpress.com/e/_9wz3pJ)&nbsp;[2](https://s.click.aliexpress.com/e/_ArgIo1)&nbsp;[3](https://s.click.aliexpress.com/e/_A1u5gH)&nbsp;[4](https://s.click.aliexpress.com/e/_9HVICt)<br>[LilyGO Store](https://www.lilygo.cc/products/t-echo-nrf52840)<br>[Banggood](https://www.banggood.com/custlink/v3mYBJCDSt)<br>[Tindie](https://www.tindie.com/products/ttgo/lilygo-t-echo-nrf52840/)<br>[Amazon](https://www.amazon.com/dp/B0B658DZ9Z)<br>[Walmart](https://www.walmart.com/ip/HGYCPP-LILYGO-T-Echo-NRF52840-SX1262-LORA-GPS-1-54-E-Paper-BLE-NFC-433-868-915MHz/966927931)
1b|LilyGO&#174;<br>T-Echo<br>**Plus**![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg)<sup>8</sup>&nbsp;<sup>9</sup>&nbsp;<sup>10</sup>|1|![](https://lilygo.cc/cdn/shop/files/LILYGO-T-ECHO-PLUS_4.jpg)|[LilyGO Store](https://lilygo.cc/products/t-echo-plus)![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg)

<sup>8</sup> - some LilyGO&#174; T-Echo product variants may not have the pressure sensor. If you need it - make sure that the option is selected in your order ;<br>
<sup>9</sup> - **868 MHz** variant is applicable for these world regions: **EU**, **RU**, **NZ**, **SA**, **IN** ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **915 MHz** - **US**, **CA**, **AU**, **KR**, **IL** ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **433 MHz** - **CN** .<br>
<sup>10</sup> - avoid purchasing of **T-Echo** with pre-installed '_Meshtastic_' unless you want to [install the **SoftRF** firmware](https://github.com/lyusupov/SoftRF/blob/master/software/firmware/binaries/README.md#nrf52840) by yourself<br>
<br>

### Recommended

Number|Part|Qty|Picture|Source
---|---|---|---|---
1|LilyGO&#174;<br>T-Echo&nbsp; Expansion module|1|![](https://github.com/lyusupov/SoftRF/blob/master/documents/images/bom/gpio_module.jpg)|[AliExpress](https://s.click.aliexpress.com/e/_AXinRH)
2|LilyGO&#174;<br>battery pack for T-Echo|1|![](https://ae04.alicdn.com/kf/S538c7b51a7e34b87b13c21dac6fc70caW.jpg_640x640.jpg)|[AliExpress](https://www.aliexpress.com/item/1005009778331337.html)

### Optional

Number|Part|Qty|Picture|Source
---|---|---|---|---
1|T-Echo ABS shell:<br>White, Black, Brown, Gray|1|![](https://user-images.githubusercontent.com/5849637/149492017-2e44c8ef-4e5a-4792-9c5b-416dabea61e1.jpg)|[AliExpress](https://s.click.aliexpress.com/e/_A9F5O5)
2|868 MHz SMA dipole antenna&nbsp;<sup>11</sup>|1|![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/bom/ant_868_1.jpg)|[AliExpress](https://www.aliexpress.com/item/32811191641.html)
3|Antenna <br>868 MHz <sup>11</sup>|1|![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/bom/ant_868_2.jpg)|[AliExpress](https://www.aliexpress.com/item/32879401562.html)
4|SMA female to uFL adapter|1|![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/bom/SMA-IPEX.jpg)|[AliExpress](https://s.click.aliexpress.com/e/_AZ3TLT)<br>
5|Antenna <br>868 MHz <sup>11</sup>|1|![](https://github.com/lyusupov/SoftRF/blob/master/documents/images/bom/ant1.jpg)|[EBay](http://www.ebay.com/itm/868mhz-antenna-868-mhz-WHIP-ANTENNA-Ham-Radio-long-range-transceiver-RF-Solution-/262595176897)<br>[AliExpress 1](https://www.aliexpress.com/item/868MHz-whip-wireless-antenna-RF-Solution-antenna-SMA-Male-1pcs/32811207766.html)&nbsp;[2](https://www.aliexpress.com/item/Antenna-868-Mhz-3dbi-Rubber-antenna-with-SMA-Plug-straight-connector/1553321879.html)
6|LilyGO&#174; T-Dongle|1|![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/bom/t-dongle-3.jpg)|[AliExpress](https://s.click.aliexpress.com/e/_AEPlEb)
7|ST-LINK V2 adapter <sup>12</sup>|1|![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/t-watch-lora-2.jpg)|[AliExpress](https://s.click.aliexpress.com/e/_9GLP8Y)

<sup>11</sup> - **868 MHz** variant is applicable for these world regions: **EU**, **RU**, **NZ**, **SA**, **IN** ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **915 MHz** - **US**, **CA**, **AU**, **IL**, **KR** ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **433 MHz** - **CN** .<br>
<sup>12</sup> - ST-LINK V2 is able to operate with 3.3V logic levels only. For 1.8V logic levels - you should consider to use genuine SEGGER J-LINK or similar equipment.

<br>

## Quick start

Use [**these instructions**](https://github.com/lyusupov/SoftRF/wiki/Badge-Edition.-Quick-start) to start operating with your delivered **Badge** device.<br>
One may also consider to [**watch this video**](https://www.youtube.com/watch?v=vQITpX5nyfg) on YouTube that was made by a user of the **Badge Edition**.

> [!TIP]  
> **LilyGO&#174; T-Echo Plus** ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg) is the best supported by recent SoftRF [**Release 1.8**](https://github.com/lyusupov/SoftRF/releases/tag/1.8) ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg) .

## Settings

[<img src="https://github.com/lyusupov/SoftRF/blob/master/documents/images/SoftRF_Tool-7.jpg" width="600" height="444">](https://github.com/lyusupov/SoftRF/wiki/SoftRF-Configuration-Tool)

Procedure of settings change is explained [on this page](https://github.com/lyusupov/SoftRF/wiki/Badge-settings).

Basic (radio) settings description is located [here](https://github.com/lyusupov/SoftRF/wiki/Settings).<br>
e-Paper UI settings description is located [there](https://github.com/lyusupov/SoftRF/wiki/SkyView-settings).

> [!IMPORTANT]  
> EASA **ADS-L** radio protocols selection is not applicable with current version of **SoftRF Tool** app for Android - use
> * [**SoftRF Configurator**](https://github.com/egzumer/softrf_configurator) app or
> * [**Online Tool**](http://soaringweather.no-ip.info/SoftRF/basic.html) method instead.

If you are an application developer and you think about to add the **Badge** configuration menu into your software, please, use:
* [C/C++ header file](https://github.com/lyusupov/SoftRF/blob/master/software/app/interface/SoftRF.h) and
* [example of usage](https://github.com/lyusupov/SoftRF/blob/master/software/firmware/source/SkyWatch/NMEAHelper.cpp#L467) (in **SkyWatch**)

## Enclosure

There are free STL files of 3D printable enclosure available for download. For details, please, read [this page](https://github.com/lyusupov/SoftRF/tree/master/case/Badge).

<br>

<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/Badge-19.jpg" height="312" width="400">

<br>
<br>

There is also an option to purchase a 3D printed enclosure as a part of the **LilyGO&#174; T-Echo** board order:

![](https://github.com/lyusupov/SoftRF/blob/master/documents/images/bom/t-echo-1.jpg)

These are two of the enclosure variants, side by side:

<img src="https://github.com/lyusupov/SoftRF/blob/master/documents/images/Badge-32.jpg" width="600" height="680">

<br>
<br>

Effective from February of year 2022, the LilyGO company has started to ship T-Echo product with molded ABS plastic enclosure.<br>
Effective from June, this enclosure type can be [ordered separately](https://github.com/lyusupov/SoftRF/wiki/Badge-Edition#optional) as well.

There are four choices of color available: cream white, black, brown, gray.

<br>

<img src="https://user-images.githubusercontent.com/5849637/153628696-f4c8f306-1f6d-4178-a8b7-e79b31bb6c3e.jpg" width="600" height="600">

<!-- **ATTENTION**: [There were reports](https://meshtastic.discourse.group/t/well-lillygos-t-echo-case-is-definitely-sla/3642) that this enclosure type may deteriorate when exposed to direct sunlight.

One may consider to apply a paint onto the enclosure to reduce this negative effect of the sun.

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Badge-43.jpg)

This result was achieved by utilizing the **Tamiya** white surface primer designated for RC models market:

![](https://github.com/lyusupov/SoftRF/blob/master/documents/images/bom/t-echo-4.jpg) -->

## Buttons

<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/Badge-21.jpg" height="289" width="400">

### Mode button function

When unit is **Off**:<br>
- press and release mode button to turn the unit **On**.

> [!IMPORTANT]
> The button press may not wake the **Badge** device up from sleep if the main battery is deeply discharged. It is recommended to charge it up for at least one hour by a USB charger, then retry.

When unit is **On**:<br>
- press and release mode button to cycle between display view modes, or
- press and release mode button 2 times to toggle display backlight On/Off, or
- press and keep holding mode button for 2-3 seconds to turn the unit **Off**.

### Touch button function

- **Radar** view - cycle between zoom levels <br>
- **Text** view &nbsp;&nbsp; - cycle between aircraft info pages <br>

### Reset button function

- press and release reset button one time to restart the SoftRF unit, or
- press and release reset button 2 times to proceed into [firmware download mode](https://github.com/lyusupov/SoftRF/tree/master/software/firmware/binaries#nrf52840).

<br>

## LEDs

<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/Badge-22.jpg" height="276" width="400">

<br>
<br>

Red &nbsp;&nbsp;&nbsp; LED - indicates battery charging status and/or power supply over micro-USB port _(when battery is not connected)_ ;<br>
Green LED - indicates unit power on status. Flashing green LED indicates low battery charge level ;<br>
Blue &nbsp;&nbsp; LED - indicates Bluetooth LE activity.<br>

## Bluetooth LE

Factory default data output setting is to deliver GNSS and air traffic information over Bluetooth LE in NMEA plain-text format.

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/Badge-24.jpg)

<br>

This data is sufficient for an app _(such as XCSoar)_ to facilitate a **Radar** view: 

<br>

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Badge-13.jpg)

<br>

These Bluetooth LE services are available:
* UART (both HM-10 and Nordic ones)
* Battery
* Bluefruit device information
* OTA firmware update

<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/Badge-26.jpg" height="515" width="300">

<br>
<br>

This is a list of mobile applications that are known good to operate with the **Badge Edition** over Bluetooth LE:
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

For more information, please, read this [**Bluetooth LE** page](https://github.com/lyusupov/SoftRF/wiki/Badge-Edition.-Bluetooth-LE).

## Two seater

One may consider to use [**SkyView EZ**](https://github.com/lyusupov/SoftRF/wiki/SkyView-EZ) as a second traffic display in a multiple seat aircraft.

<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/Badge-29.jpg" height="543" width="600">

<br>
<br>

Recommended wireless connection method of the **SkyView** to the **Badge** is: **Bluetooth LE**<br>
This is an example of the [**EZ** settings](https://github.com/lyusupov/SoftRF/wiki/SkyView-settings):

<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/Badge-30.jpg" height="457" width="300">

<br>

> [!IMPORTANT]  
> There is only one active Bluetooth LE connection possible.<br>
> When the [**SkyView EZ**](https://github.com/lyusupov/SoftRF/wiki/SkyView-EZ) is connected to the **Badge** - you will not be able to use your smartphone app together with the SoftRF unit at the same time.

<br>

## Aircrafts database

The **Badge Edition** is able to use internal 2 Mbyte flash memory storage to operate with 'Aircrafts Database' ( [OGN DDB](http://wiki.glidernet.org/ddb) ): <!-- <sup>13</sup><br> -->

<p><img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/Badge-37.jpg" width="300">&nbsp;&nbsp;<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/Badge-38.jpg" width="300"></p>

For details, please, read this [**Aircrafts database** page](https://github.com/lyusupov/SoftRF/wiki/Badge-Edition.-Aircrafts-database)

<!-- <sup>13</sup> - this feature is a part of [Stable **Release 1.0** firmware](https://github.com/lyusupov/SoftRF/releases/tag/1.0) update. -->

<br>

## Battery life

Current consumption from 3.7 Volt battery:

Mode|Average current
---|--- 
Active<br>backlight OFF|<p align="center">42 mA</p>
Active<br>backlight ON|<p align="center">55 mA</p>
Sleep|<p align="center">0.25 mA</p> 

Operating time from a full charge depends on your actual battery capacity.

## Display care

For e-Paper display care recommendations, please, read [this page](https://github.com/lyusupov/SoftRF/wiki/Badge-Edition.-Display-care).

## Expansion module

There are two types of the expansion module available.<br>
The first one is a bare-bone pin-to-pin cable. The second one is populated with MPU-9250 IMU sensor and MSM261 MEMS microphone.

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Badge-44.jpg)

For more details, please, read a separate [**Expansion module** page](https://github.com/lyusupov/SoftRF/wiki/Badge-Edition.-Expansion-module).

<br>

## Optional equipment

**SoftRF** [**WebTop USB**](https://github.com/lyusupov/SoftRF/wiki/WebTop-USB) (USB to Wi-Fi adapter)

<img src="https://user-images.githubusercontent.com/5849637/172063987-6241aa4b-cb31-4df0-961c-80d815bdd052.jpg" width="500"><br>

<br>

## Additional information on T-Echo board

1. [LilyGO&#174; product info](https://www.lilygo.cc/products/t-echo-nrf52840)
2. LilyGO&#174; T-Echo [product support pages on GitHub](https://github.com/Xinyuan-LilyGO/T-Echo)
3. [Schematics](https://github.com/Xinyuan-LilyGO/T-Echo/blob/main/schematic/T-Echo_Schematic.pdf) ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg)
4. LilyGO&#174; videos on:<br>
    * Twitter: [1](https://twitter.com/lilygo9/status/1383323118756712457) , [2](https://twitter.com/lilygo9/status/1399289337997529089) , [3](https://twitter.com/lilygo9/status/1400454056246616070)<br>
    * YouTube: [1](https://www.youtube.com/watch?v=1Gyg51ySmrI)
5. Videos made by the **Badge** users: [**1**](https://www.youtube.com/watch?v=vQITpX5nyfg) , [2](https://www.youtube.com/watch?v=vmusobZuuo0) , [3](https://www.youtube.com/watch?v=6yr7QQw5JGM) , [4](https://www.youtube.com/watch?v=RXgksHji9nk) ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg)
6. [Hackster.io article](https://www.hackster.io/news/lilygo-s-t-echo-is-a-tiny-battery-powered-epaper-display-with-lora-bluetooth-nfc-and-gps-radios-5b6e1ad5fb5e)
7. Photo taken by a **Badge** user:

<img src="https://m.media-amazon.com/images/I/71Vk+S0dkkL.jpg" width="800">

<br>
<br>
<br>

## Upgrade of sub-1GHz radio with most recent Semtech LR1121

<br>

<img src="https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Badge-55.jpg" width="600">

<br>
<br>

The upgrade is possible by obtaining an HPDTeK HPD-16E _( LR1121 based )_ module.

> [!TIP]
> The modules pictured below have been delivered from [**LilyGO Store**](https://lilygo.cc/) ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg)

<br>

<img src="https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Prime3-35.jpg" width="800">

<br>
<br>

The module is mostly pin compatible with previous HPDTeK HPD-16A _( SX1262 based )_ one.<br>

<img src="https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Badge-57.jpg" width="800">

<br>
<br>
<br>

Here is a boot log of **Badge Edition** with new Semtech LR1121 radio been taken over it's USB console

<br>

<img src="https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Badge-56.jpg" width="800">

<br>
