**UPDATE**<br>

The SoftRF **Nano Edition**&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg) described on this page  was first introduced in **2025**. The device operates with most of air traffic radio protocols except ADS-B @ 1090 MHz. This is a hardware limitation applied by previous Semtech LR1121 radio IC been used<br>
Today, in **2026**, there is a new [**Retro Mk.II**](https://github.com/lyusupov/SoftRF/wiki/Retro-Edition-MkII) design available. It is  equipped with Semtech most recent **LR2021**&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg) radio. The **Retro Mk.II** can serve as a complimentary ADS-B air traffic receiver.<br>

[<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/Retro2-banner.jpg">](https://github.com/lyusupov/SoftRF/wiki/Retro-Edition-MkII)

Below is a complete description of SoftRF **Nano Edition**&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg) design which is still available on the market.

***

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Nano-1.jpg)
<!--<img src="https://www.radiomasterrc.com/cdn/shop/files/05_b88ac8e6-7ce5-497f-96a9-2761cd12316f_1800x1800.jpg" width="600">-->

<br>

* [Compatibility](https://github.com/lyusupov/SoftRF/wiki/Nano-Edition#compatibility-1)
* [Nano vs UAV](https://github.com/lyusupov/SoftRF/wiki/Nano-Edition#nano-vs-uav)
* [Disclaimer](https://github.com/lyusupov/SoftRF/wiki/Nano-Edition#disclaimer)
* [Bill of materials](https://github.com/lyusupov/SoftRF/wiki/Nano-Edition#bill-of-materials)
    * [Required](https://github.com/lyusupov/SoftRF/wiki/Nano-Edition#required)
    * [Optional](https://github.com/lyusupov/SoftRF/wiki/Nano-Edition#optional)
* [Wiring](https://github.com/lyusupov/SoftRF/wiki/Nano-Edition#wiring)
* [Quick start](https://github.com/lyusupov/SoftRF/wiki/Nano-Edition#quick-start)
* [Settings](https://github.com/lyusupov/SoftRF/wiki/Nano-Edition#settings)
* [LED](https://github.com/lyusupov/SoftRF/wiki/Nano-Edition#led)
* [Button](https://github.com/lyusupov/SoftRF/wiki/Nano-Edition#button)
* [Links](https://github.com/lyusupov/SoftRF/wiki/Nano-Edition#additional-information-on-radiomaster-xr1) 

<br>

**Nano Edition** is a successor of SoftRF [**UAV Edition**](https://github.com/lyusupov/SoftRF/wiki/UAV-Edition).

It is supposed to require minimal skills from a builder to begin with and gives an opportunity to evaluate if the SoftRF technology is appropriate for your needs.<br>
<br>
The **Nano** is based upon third-party's hardware - [**RadioMaster&#174; XR1**](https://github.com/lyusupov/SoftRF/wiki/Nano-Edition#required) product, which is available for direct purchase from manufacturer at more or less reasonable price (10+ USD).<br>

![](https://cdn.shopify.com/s/files/1/0609/8324/7079/files/10_d9fe5e8e-f698-4545-a665-3147b5065c8c_480x480.jpg)

<img src="https://cdn.shopify.com/s/files/1/0609/8324/7079/files/09_dd73355f-ff71-4d14-ad4a-726095252696.jpg">

<br><br>

The **RadioMaster&#174; XR1** is an example of cutting edge technology. It contains:
* Espressif ESP32-C3 SoC ;
* 4 MBytes of internal flash memory ;
* Semtech LR1121&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg) Long Range Low Power RF Transceiver

<br>

## Compatibility <sup>1</sup>
Type|Protocol|FLARM|OGN tracker|PilotAware|Skytraxx|SoftRF
---|---|---|---|---|---|---
Radio|FLARM AIR V7|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>|||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_yellow_32.png)</p>|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>
&nbsp;|<p align="center">OGNTP</p>||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>|||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>
&nbsp;|<p align="center">P3I</p>|||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>
&nbsp;|<p align="center">FANET+</p>||||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>
&nbsp;|<p align="center">SRD&nbsp;860<br>ADS-L</p>||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_yellow_32.png)</p>|||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_yellow_32.png)</p>
Data|<p align="center">MAVLINK</p>|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>|||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>
<!-- Data|FLARM NMEA|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>
&nbsp;|Garmin GDL90|||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>
&nbsp;|<p align="center">Dump1090 &nbsp;</p>|||||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p> -->

<sup>1</sup> - it is necessary for a reader to feel the difference between statement "**compatible**"
and statement "**fully compatible**".<br>
&nbsp;&nbsp;&nbsp;&nbsp; SoftRF implements only a reasonable minimum of the protocols specs.
No "bells and whistles" so far.

<br>

## Nano vs UAV

This is a picture of [**UAV**](https://github.com/lyusupov/SoftRF/wiki/UAV-Edition) and **Nano** Editions, side by side.

<br>

<img src="https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Nano-2.jpg" width="600">

<br>
<br>
<br>

Edition|[UAV](https://github.com/lyusupov/SoftRF/wiki/UAV-Edition)|Nano&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg)|
---|---|---
First appearance|2017|2025
Manufacturer|you|RadioMaster
SoC|Espressif<br>ESP8266 or ESP32|Espressif<br>ESP32-C3
Flash memory|2 MB (ESP8266)<br>&nbsp;&nbsp;&nbsp;&nbsp;or<br>4 MB (ESP32)|4 MB
sub-1GHz radio|Nordic nRF905<br>&nbsp;&nbsp;&nbsp;&nbsp;or<br>Semtech SX1276|Semtech LR1121&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg)
sub-1GHz antenna|external, SMA|external, IPEX-1 ( U.FL )
LED|1 pc. single color|1 pc. RGB
Buttons|2 pcs. (RST, USER)|1 pc. (BOOT)

<br>

## Disclaimer

SoftRF firmware for Nano Edition is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  

In general a lot of Chinese DIY electronics manufacturers are known to behave this way:
* sometimes they may not apply necessary **Q.C.** before releasing of a product from factory ;
* they may arbitrary change schematics and electronic components from one batch to the next one.

Author of SoftRF firmware:
* will reject any hardware related claims associated with RadioMaster&#174; XR1 product. Ask for support from seller or manufacturer ;
* reserves the right to suspend or terminate support of RadioMaster&#174; XR1 in the firmware at any time.

For the time being ( June'25 ) there were **no** critical hardware issues reported for current version of the XR1 product. However things my change over the time...<br>
If you have issues with bringing up your new RadioMaster&#174; XR1 or just not happy with the board - be prepared to execute your Purchase Protection plan.

<br>

## Bill of materials

### Required

Number|Part|Qty|Picture|Source
---|---|---|---|--- 
1|RadioMaster&#174;<br>XR1<!--&nbsp;<sup>2</sup>-->|1|![](https://www.radiomasterrc.com/cdn/shop/files/RP1-2.4_900_1800x1800.png)|[AliExpress 1](https://s.click.aliexpress.com/e/_oDLR2Xc)&nbsp;[2](https://www.aliexpress.com/item/1005008449852662.html)<br>[RadioMaster&nbsp;Store](https://www.radiomasterrc.com/products/xr1-nano-multi-frequency-expresslrs-receiver)<br>[Banggood](https://www.banggood.com/custlink/mDm8sKupjB?title=XR1)

<!--<sup>2</sup> - **868 MHz** variant is applicable for these world regions: **EU**, **RU**, **NZ**, **SA**, **IN** ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **915 MHz** - **US**, **CA**, **AU**, **KR**, **IL**.<br>-->

### Optional

The clip and adapter are not required for daily use but can make sense for firmware recovery & troubleshooting.

Number|Part|Qty|Picture|Source
---|---|---|---|--- 
2|Test Stand PCB Clip 2.54mm Spacing|1|![](https://ae04.alicdn.com/kf/S63719ca0867849e3a39b7fb300ea9d91U.jpg)|[AliExpress](https://s.click.aliexpress.com/e/_opokCJY)
3|CP2102 USB 2.0 to TTL UART serial converter|1|![](https://github.com/lyusupov/SoftRF/blob/master/documents/images/bom/cp2102.jpg)|[AliExpress](https://s.click.aliexpress.com/e/_okiKpoe)

<br>

## Wiring

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Nano-4.jpg)

<br>

Data protocol|Baud rate
---|---
MAVLink 1.0|57600

<br>

## Quick start

1. Download an appropriate version of SoftRF firmware from [this location](https://github.com/lyusupov/SoftRF/tree/master/software/firmware/binaries/ESP32C3/SoftRF) and unzip the archive ; <br>
<!--For the time being users of **Nano Edition** should [build and install the SoftRF firmware](https://github.com/lyusupov/SoftRF/tree/master/software/firmware/source#esp32) by themselves.-->

2. **RadioMaster&#174; XR1** comes with pre-installed [**ExpressLRS**](https://github.com/ExpressLRS/ExpressLRS) firmware.<br>
One can use ExpressLRS WebUI to make a backup and install SoftRF firmware afterwards.<br>
Apply **SoftRF.ino.bin** firmware file taken from the ZIP above ;

<br>

<img src="https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Nano-3.jpg" width="800">

<br>
<br>
<br>

> [!WARNING]  
> [Recent releases of ExpressLRS firmware](https://github.com/ExpressLRS/ExpressLRS/releases/tag/3.6.0) ( V3.6.0+ ) may silently install a specific "drone" code into internal firmware of LR1121 radio at first boot time.<br>
> In order to get the device working with SoftRF - one needs to install the **V3.5**.x ELRS firmware first then rollback the LR1121 internal firmware as explained in these [**Release Notes**](https://github.com/ExpressLRS/ExpressLRS/releases/tag/3.6.0).<br>
> ___
> <img width="700" alt="image" src="https://github.com/user-attachments/assets/0396b0a9-1775-4f66-b4a7-d4f5bdd85b42" />
>
> ___
> This is an example of a good looking LR1121 firmware in the factory default state<br>
> <br>
>
> <img width="800" alt="image" src="https://github.com/user-attachments/assets/664dd649-a1dd-4fd0-bcc6-8a05cb7f38e0" />

<br>

3. Move your **Nano** and autopilot into an area of good GPS/GLONASS/BeiDou/Galileo reception, turn on and leave nearby.

4. Connect your Tablet/Cellphone to SoftRF Wi-Fi Access Point.<br> 
**SSID**: SoftRF-XXXXXX<br>
**Key**: 12345678<br>

5. Open up a browser then proceed to this URL: _http://192.168.1.1_ <br>
This is an example of a good looking SoftRF **Nano Edition** WebUI status page:

<img src="https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Nano-5.jpg" width="800">

<br>
<br>

> [!IMPORTANT]  
> In order to succeed, your autopilot (**AP**) has to be configured in [**Mission Planner**](https://github.com/ArduPilot/MissionPlanner) as explained on this page:<br>
> [http://ardupilot.org/copter/docs/common-ads-b-receiver.html#setup-through-the-ground-station](http://ardupilot.org/copter/docs/common-ads-b-receiver.html#setup-through-the-ground-station)
>
> ### From AP to SoftRF
>
> #### Required
>
> `MAVLINK_MSG_ID_HEARTBEAT`<br>
> `MAVLINK_MSG_ID_SYSTEM_TIME` - accurate GNSS time for Air V7 / ADS-L / OGNTP frequency hopping<br>
> `MAVLINK_MSG_ID_GPS_RAW_INT` - own aircraft position<br>
>
> #### Recommended
>
> `MAVLINK_MSG_ID_SYS_STATUS` - AP battery charge level<br>
> `MAVLINK_MSG_ID_VFR_HUD` - barometric altitude<br>
> `MAVLINK_MSG_ID_ATTITUDE` - pitch, roll, yaw<br>
> `MAVLINK_MSG_ID_ADSB_VEHICLE` - traffic from other connected ADS-B receivers (if any)<br>
>
> ### From SoftRF to AP
>
> `MAVLINK_MSG_ID_ADSB_VEHICLE` - air traffic received by SoftRF sub-1GHz radio<br>
> request for `MAV_DATA_STREAM_EXTENDED_STATUS`<br>
> request for `MAV_DATA_STREAM_EXTRA3`<br>

<br>

6. When a signal is received from local air traffic, a corresponding icon is displayed in the **Mission Planner**:

<img src="https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Nano-6.jpg" width="800">

<br>
<br>

## Settings

Description of Web UI settings is located [here](https://github.com/lyusupov/SoftRF/wiki/Settings).

### Default settings

Mode|Radio protocol|Aircraft type
---|---|---
UAV|[**EASA ADS-L**](https://www.easa.europa.eu/en/downloads/137503/en) ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg)|UAV

> [!IMPORTANT]  
> Default radio protocol setting for the **Nano Edition** is **ADS-L**.<br>However, most of other SoftRF devices use **OGNTP** protocol as the default one.<br>Devices can "see" each other when they operate on the same radio protocol only !

<br>

## LED

RGB LED gets lit with steady green color to indicate device power on status.

## Button

When unit is **Off**:<br>
- press, keep holding, supply power, then release the button to enter into `Espressif Service Mode`.

When unit is **On**:<br>
- any button press has no effect.

<br>

## Additional information on RadioMaster XR1

1. [RadioMaster&#174; XR1 product page](https://www.radiomasterrc.com/products/xr1-nano-multi-frequency-expresslrs-receiver)
2. [User Manual](https://cdn.shopify.com/s/files/1/0609/8324/7079/files/XR1.pdf)
3. [ExpressLRS on GitHub](https://github.com/ExpressLRS/ExpressLRS)
4. [Oscar Liang article](https://oscarliang.com/radiomaster-xr1-xr2-xr3-xr4-elrs-receivers/)
5. [SoftRF UAV Edition thread on **ArduPilot**.org forum](https://discuss.ardupilot.org/t/diy-flarm-ogn-fanet-receiver-for-displaying-gliders-and-motorplanes-in-mission-planner/39341)
6. [A thread on **iNav** GitHub](https://github.com/iNavFlight/inav/issues/11065) <!--&nbsp; , &nbsp; [**SoftR**F & iNav video on YouTube](https://www.youtube.com/watch?v=Ypb1H49XuPY) -->
<!-- 7. [Reverse engineered schematic of RadioMaster XR1](https://github.com/sanko0112/Racelink/tree/main/Radiomaster_XR1_Shematic) -->


