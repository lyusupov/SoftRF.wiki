**UPDATE**<br>

The SoftRF **Prime MkII** device described on this page  was first introduced in **2018**.<br>
Today, in **2026**, there is a new [**Prime MkIII**](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkIII) design available. It is way more advanced than the previous one.<br>

[<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/Prime3-banner.jpg">](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkIII)

Below is a complete description of older SoftRF **Prime MkII** design which is still available on the market.

***

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/7_plus_2.jpg)

* [FAI SGP Final'19 (Spain)](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkII#fai-sailplane-grand-prix-world-final-2019)
* [Compatibility](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkII#compatibility-1)
* [Certificates](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkII#certificates)
* [Disclaimer](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkII#disclaimer)
* [Bill of materials](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkII#bill-of-materials)
* [Quick start](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkII#quick-start)
* [Settings](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkII#settings)
* [Enclosure](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkII#enclosure)
* [Battery life](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkII#battery-life)
* [Optional equipment](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkII#optional-equipment)
* [Links](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkII#additional-information-on-t-beam-board) <!-- ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/updated-icon.gif) -->
* [Upgrade of sub-1GHz radio with most recent **Semtech LR2021**](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkII#upgrade-of-sub-1ghz-radio-with-most-recent-semtech-lr2021) ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg)
* [What's new in rev. 1.2 of TTGO T-Beam](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkII#t-beam-v12)
* [What's new in rev. 1.0 and 1.1 of TTGO T-Beam](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkII#t-beam-v10-v11)

**Prime Edition Mark II** is a successor of original SoftRF [**Prime Edition**](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition).

<br>

<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/SoftRF-Case-v5-Exterior-3dBi.jpg" height="679" width="400">

<br>
<br>

It is supposed to require minimal skills from a builder to begin with and gives an opportunity to evaluate if the SoftRF technology is appropriate for your needs.<br>
<br>
**Prime Edition Mark II** is based on third-party's hardware - [**TTGO T-Beam**](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkII#bill-of-materials) board, which is available for direct purchase from manufacturer at more or less reasonable price (30+ USD).

<p><img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/TTGO_TBeam_1.jpg" height="350" width="350"><img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/TTGO-TBeam_2.jpg" height="350" width="350"></p>

The **Prime Mark II** has most of the features of the [**Standalone Edition**](https://github.com/lyusupov/SoftRF/wiki/Standalone-Edition), however it does **not** have the following:
- NeoPixel LED display;
- Audio buzzer;
- Barometric sensor;
- Option to fit a genuine Nordic NRF905.
 
Effective from July 13th of year 2018 the **LilyGO** manufacturer has started to ship the **T-Beam** board with SoftRF firmware been pre-installed **by default**.

## FAI Sailplane Grand Prix World Final 2019

[Photo 1](https://www.facebook.com/faisgp/photos/a.690760861013640/2219208191502225/)

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Prime2_fsgp2019_1.jpg)

[Photo 2](https://www.facebook.com/faisgp/photos/a.634893656600361/2225983867491324/)

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Prime2_fsgp2019_2.jpg)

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

<!--
:exclamation: **NOTICE**: The manufacturer may ship you the board with outdated firmware (1.0-RC3) that have no support of **T-Beam**'s built-in GPS receiver yet :

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/webupdate-5.jpg) 

<br>

In this case, follow [these instructions](https://github.com/lyusupov/SoftRF/tree/master/software/firmware/binaries#esp32) to update your firmware onto the most recent one.
<br>
-->

## Certificates

Effective from July 1st of year 2022 the **TTGO T-Beam V1.1** has the following certificate of compliance :

* (EU) CE : [**RED**](https://cdn.shopify.com/s/files/1/0617/7190/7253/files/T-BEAM_V1.1_CE_RED.pdf?v=1691477907)

and effective from July 26th of year 2022 the product has this certificate as well :

* (US) FCC ID : [**2ASYE-T-BEAM**](https://fccid.io/2ASYE-T-BEAM)

## Disclaimer

SoftRF firmware for Prime Edition Mark II is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.

In general a lot of Chinese DIY electronics manufacturers are known to behave this way:
- sometimes they may not apply necessary **Q.C.** before releasing of a product from factory ;
- they may arbitrary change schematics and electronic components from one batch to the next one ;
- they may terminate manufacturing of a board just few months after initial production. 
 
Because of that, author of SoftRF:
- will reject any hardware related claims associated with TTGO T-Beam board. Ask for support from seller or manufacturer ;
- reserves the right to suspend or terminate support of TTGO T-Beam in the firmware at any time.

For the time being ( June '18 ) there were **no** critical hardware issues reported for current version of the T-Beam board. However things my change over the time...<br>
If you have issues with bringing up your new T-Beam or just not happy with the board - be prepared to execute your Purchase Protection plan.


## Bill of materials

Number|Part|Qty|Picture|Source
---|---|---|---|--- 
1|TTGO T-Beam <sup>1</sup>&nbsp;<sup>2</sup>|1|<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/TTGO_TBeam_1.jpg" height="300" width="300">|V12 with SX12**62**: ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg)<br>[AliExpress 1](https://s.click.aliexpress.com/e/_dTnxWSv)&nbsp;[2](https://www.aliexpress.com/item/4001286458852.html)&nbsp;[3](https://s.click.aliexpress.com/e/_dZiTdal)&nbsp;[4](https://www.aliexpress.com/item/4001287221970.html)<br><br>V12 with SX12**76**: ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/updated-icon.gif)<br>[AliExpress 1](http://s.click.aliexpress.com/e/clSbLKmc)&nbsp;[2](https://www.aliexpress.com/store/product/TTGO-T-Beam-ESP32-Wi-Fi-Bluetooth-ESP-32-gps-NEO/2090076_32875743018.html)<!-- https://www.aliexpress.com/item/-/32873069780.html -->&nbsp;[3](http://s.click.aliexpress.com/e/cdQXzJuG)<!--https://www.aliexpress.com/item/-/32873105485.html-->&nbsp;[4](https://www.aliexpress.com/item/-/32908720374.html)<!-- &nbsp;[4](https://www.aliexpress.com/item/-/32889583204.html)-->&nbsp;[5](http://s.click.aliexpress.com/e/gFsSXKg)<!--https://www.aliexpress.com/store/product/TTGO-T-Beam-868-915-ESP32-Wi-Fi-Bluetooth/1983387_32895091799.html --><br>[Banggood](https://www.banggood.com/custlink/vvvGPtjyrJ)<br>[Ebay](https://www.ebay.com/itm/TTGO-T-Beam-ESP32-Wireless-Bluetooth-WiFi-Module-ESP-32-GPS-NEO-6M-SMA-LORA-32-/153024103073)<br>[Amazon US](https://www.amazon.com/T-Beam-wireless-Bluetooth-Module-Battery/dp/B07DGF3S22)<br>[Amazon CA](https://www.amazon.ca/dp/B07DGF3S22)<br>[Alibaba](https://www.alibaba.com/product-detail/TTGO-T-Beam-ESP32-LORA-32_60761266366.html?spm=a2747.manage.list.89.58e971d2Rm1zbW)<br><br><!-- V11: ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg)<br>[AliExpress](https://www.aliexpress.com/item/32875743018.html)<br><br> -->V07 (SX12**76** only):<br>[AliExpress](http://s.click.aliexpress.com/e/EKQW70xe)<br> 
2|Antenna <br>868 MHz <sup>1</sup>|1|![](https://github.com/lyusupov/SoftRF/blob/master/documents/images/bom/ant1.jpg)|[EBay](http://www.ebay.com/itm/868mhz-antenna-868-mhz-WHIP-ANTENNA-Ham-Radio-long-range-transceiver-RF-Solution-/262595176897)<br>[AliExpress 1](https://www.aliexpress.com/item/868MHz-whip-wireless-antenna-RF-Solution-antenna-SMA-Male-1pcs/32811207766.html)&nbsp;[2](https://www.aliexpress.com/item/Antenna-868-Mhz-3dbi-Rubber-antenna-with-SMA-Plug-straight-connector/1553321879.html)  
3|Samsung 18650 Li-Ion battery|1|![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/bom/samsung-18650.jpg)|[AliExpress 1](https://s.click.aliexpress.com/e/_Dc8jqVL)&nbsp;[2](https://www.aliexpress.com/item/1005002767974484.html)&nbsp;[3](https://www.aliexpress.com/item/1005004257157381.html)

<sup>1</sup> - **868 MHz** variant is applicable for these world regions: **EU**, **RU**, **NZ**, **SA**, **IN** ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **915 MHz** - **US**, **CA**, **AU**, **IL**, **KR** ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **433 MHz** - **CN** .<br>
<sup>2</sup> - avoid purchasing of **T-Beam** with pre-installed '_Meshtastic_' unless you want to [install the **SoftRF** firmware](https://github.com/lyusupov/SoftRF/blob/master/software/firmware/binaries/README.md#esp32) by yourself<br>
<br>
![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/bom/tbeam_variants.jpg)
<br>

## Quick start

Use [these instructions](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkII.-Quick-start) to start operating with your delivered **Prime MkII** board.

## Settings

Description of Web UI settings is located [here](https://github.com/lyusupov/SoftRF/wiki/Settings).

## Enclosure

STL files of 3D printable enclosure are available. For details, please, read [this page](https://github.com/lyusupov/SoftRF/tree/master/case/v5).

<br>

<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/SoftRF-Case-v5-Components.jpg" height="296" width="350">

<br>
<br>

## Battery life

Current consumption from 3.7 Volt battery:

T-Beam variant|V02-V07|V08-V12
---|---|--- 
Active mode|<p align="center">280-300 mA</p>|<p align="center">160-180 mA</p>
Sleep|<p align="center">N/A</p>|<p align="center">0.6-0.9 mA</p> 
Power off|<p align="center">0</p>|<p align="center">50-90 uA</p> 

Operating time from a full charge depends on your actual battery capacity.

## Optional equipment

[**SkyView EZ**](https://github.com/lyusupov/SoftRF/wiki/SkyView-EZ) ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg) is a DIY companion device for **SoftRF Prime Mark II**.

<p><img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/skyview-16-ePaper-vs-OLED.jpg" height="296" width="400">&nbsp;&nbsp;&nbsp;<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/skyview-29-holder.jpg" height="296" width="243"></p>

<br>

[**SkyView Pico**](https://github.com/lyusupov/SoftRF/wiki/SkyView-Pico)&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg)

<p>&nbsp;&nbsp;&nbsp;<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/skyview-46.jpg" height="347" width="243"></p>

<br>

* [Badge Edition](https://github.com/lyusupov/SoftRF/wiki/Badge-Edition) ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg)

<p><img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/Badge-18.jpg" height="300" width="258">&nbsp;&nbsp;&nbsp;<img src="https://github.com/lyusupov/SoftRF/blob/master/documents/images/bom/t-echo-1.jpg" height="300" width="284"></p>


<br>

[**Dongle Edition**](https://github.com/lyusupov/SoftRF/wiki/Dongle-Edition) ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg)

<p><img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/t-motion-22.jpg" width="303" height="160">&nbsp;<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/t-motion-21.jpg" width="340" height="160"></p>

<br>

[**Uni Edition**](https://github.com/lyusupov/SoftRF/wiki/Uni-Edition)

<p><img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/bom/LPSTK-CC1352R.png" width="275" height="200">&nbsp;<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/Uni-3.jpg" width="154" height="200"></p>

<br>

[**Flight Recorder**](https://github.com/lyusupov/SoftRF/wiki/Flight-Recorder)

<p><img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/iLogger-boot.jpg" width="186" height="260">&nbsp;<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/iLogger-SeeYou.JPG" width="494" height="260"></p>

<br>

## Additional information on T-Beam board

1. [LilyGO&#174; product info](http://www.lilygo.cn/prod_view.aspx?Id=1265)
2. Schematics: [V07](https://github.com/Xinyuan-LilyGO/LilyGO-T-Beam/blob/a45c3b17842c5c377a8bc8475ae529ba0b90f9b4/schematic/LilyGo_TBeam_V0.7.pdf)&nbsp;,&nbsp;[V10](https://github.com/Xinyuan-LilyGO/LilyGO-T-Beam/blob/a45c3b17842c5c377a8bc8475ae529ba0b90f9b4/schematic/LilyGo_TBeam_V1.0.pdf)&nbsp;,&nbsp;[V11](https://github.com/Xinyuan-LilyGO/LilyGO-T-Beam/blob/a45c3b17842c5c377a8bc8475ae529ba0b90f9b4/schematic/LilyGo_TBeam_V1.1.pdf)&nbsp;,&nbsp;[V12](https://github.com/Xinyuan-LilyGO/LilyGo-LoRa-Series/blob/master/schematic/LilyGo_TBeam_V1.2.pdf) ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg)
3. [TTGO's GitHub](https://github.com/LilyGO/TTGO-T-Beam)
4. [TTN Forum thread](https://www.thethingsnetwork.org/forum/t/big-esp32-sx127x-topic-part-2/11973)
5. [Introduction video](https://youtu.be/w1Saxj4Ete4), made by Lily Zhong<!-- 6. [YouTube video review](https://www.youtube.com/watch?v=cjVwTf8iDFY), made by Andreas Spiess -->
6. [Naviter Oudie settings](https://github.com/ivonovak/SoftRF-Naviter-Oudie/wiki)

<br>

## Upgrade of sub-1GHz radio with most recent Semtech LR2021

The upgrade is possible by obtaining a **LilyGO T-LR2021** module.

> [!TIP]
> The modules _( p/n H809-A )_ pictured below have been delivered from [**LilyGO Store**](https://lilygo.cc/) ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg)

<br>

<!--<img src="https://github.com/user-attachments/assets/638819bd-cfa0-420f-a393-723e0921a9f0" width="800">-->
<img width="800"  src="https://github.com/user-attachments/assets/da5a9aec-264e-4ac0-8ddc-bbba89e88675" />

<br>
<br>
<br>

The module is pin compatible with HPDTeK HPD-13A _( SX1276 based )_ one.<br>
**Schematics:** https://github.com/Xinyuan-LilyGO/T-Display-P4/blob/main/project/LR2021_868_915_V1.0.pdf

<img src="https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Prime2_LR2021_1.jpg" width="800">

<br>
<br>
<br>

Solder antenna jumper wire as follows:

<br>

<img width="600" src="https://github.com/user-attachments/assets/a5c3bbda-d189-48ad-a55c-8a0947ed32fb" />

<br>
<br>

Apply this protocol setting to select **ADS-B ES @ 1090 MHz**.

<br>

<img width="721" src="https://github.com/user-attachments/assets/b9808cc4-7520-4d61-a379-d2aeada57a8f" />

<br>
<br>
<br>

The radio has been initialized by SoftRF firmware and is able to receive ADS-B ES ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg)

<br>

<img width="721" src="https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Prime2_LR2021_2.jpg">

<br>
<br>

One can access to **Prime Mark II** "raw" ADS-B air traffic data by means of the WebUI.<br>
Open this URL up in a browser: http://192.168.1.1/modes

<br>
<img width="600" src="https://github.com/user-attachments/assets/4afc0fe1-25be-40a0-ba7e-a63998415079" />

<br>
<br>

Apply this protocol setting to select **ADS-B UAT @ 978 MHz**.

<!--
> [!IMPORTANT]
> For the time being, in order to use **UAT** @ 978 MHz receive feature - one should [**build and install the SoftRF firmware binary**](https://github.com/lyusupov/SoftRF/tree/master/software/firmware/source#esp32) by him/herself.<br>
-->

<br>

<img width="716" src="https://github.com/user-attachments/assets/d74d812f-f136-43ac-b9de-1356c94a97bc" />

<br>
<br>
<br>

The radio is able to receive ADS-B UAT ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg) as well

<br>

<img width="721" src="https://github.com/user-attachments/assets/5b46ba36-12cf-41e2-9628-328a9925274f" />

<br>
<br>
<br>

## T-Beam V1.2

Effective from April of year 2023 the **LilyGO** manufacturer has started to ship revision V1.2 of the **T-Beam** board. ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg)<br>

Discontinued AXP192 PMU has been replaced by the new AXP2101 one.<br>
See [schematic file of the T-Beam V1.2](https://github.com/Xinyuan-LilyGO/LilyGo-LoRa-Series/blob/master/schematic/LilyGo_TBeam_V1.2.pdf) for more details.<br>

**T-Beam V1.2** is supported by SoftRF firmware since [**Release 1.2**](https://github.com/lyusupov/SoftRF/releases/tag/1.2).<br> 

## T-Beam V1.0-V1.1

Effective from August of year 2019 the **LilyGO** manufacturer has started to ship revision V10 (a.k.a. T22_V1.0 20190612) of the **T-Beam** board. <!-- Same as before, it comes with SoftRF firmware 1.0-RC6+ been pre-installed **by default**. --><br>
Effective from May of year 2020 the **LilyGO** manufacturer has started to ship revision V11 (a.k.a. T22_V1.1 20191212) of the **T-Beam** board.<br>

LilyGO engineers have made some major and minor improvements over previous revisions of the board, such as:
- AXP192 PMU is now in use ;
- GPS PPS output signal is connected to an ESP32's GPIO pin.
 
They've applied some hardware bug fixes as well. To name a few: [#3](https://github.com/LilyGO/TTGO-T-Beam/issues/3) , [#8](https://github.com/LilyGO/TTGO-T-Beam/issues/8) .

Revision V11 (a.k.a. T22_V1.1 20191212) of T-Beam board is available in two variants of sub-1GHz radio modules:
- HPDTek HPD13/4A - it uses Semtech SX12**76/8** IC, or
- HPDTek HPD16A - with Semtech SX12**62** IC. <sup>2</sup>

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/T-SX-1262.jpg)

<sup>2</sup> - SX12**62** is the most recent sub-1GHz radio IC from Semtech Corp. 

Both of radio modules are supported since revision [1.0-RC8](https://github.com/lyusupov/SoftRF/releases/tag/1.0-rc8) of **SoftRF** firmware for ESP32 platform.

The board's PCB layout has been changed. RF antenna connector is now off-center:<br>

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/Prime2_T22_V10_1.jpg)

Location of micro-USB connector and buttons is also a little bit different:<br>

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/Prime2_T22_V10_2.jpg) 

Differences of exterior between revisions 10 and 11 of the T-Beam board are self-explained on this picture:<br>

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/Prime2_T22_V11_1.jpg) 

<br>

<!--

---

**ATTENTION** !

 There were reports that some of the **V10 boards has become delivered without SoftRF firmware** in it.<br>
Contact to your seller and/or manually install most recent (1.0-**RC7**) firmware as follows:
1) take [this file](https://github.com/lyusupov/SoftRF/raw/master/software/firmware/binaries/ESP32/SoftRF/SoftRF-firmware-v1.0-rc7-ESP32.zip), and
2) follow [these instructions](https://github.com/lyusupov/SoftRF/blob/master/software/firmware/binaries/README.md#esp32).

---

-->

### Power button function <sup>3</sup>

When unit is **Off**:<br>
 - press and release power button to turn the unit **On**.

When unit is **On**:<br>
- press and keep holding power button for 3-5 seconds to put the unit in **Sleep mode**, or
- press and keep holding the button for 6+ seconds to put the unit in complete **Power Off** state.

<sup>3</sup> - valid for V08-V12 T-Beam hardware with SoftRF firmware revision [RC7](https://github.com/lyusupov/SoftRF/releases/tag/1.0-rc7) or a more recent one
