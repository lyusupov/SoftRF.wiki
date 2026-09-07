
![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/Retro2-2.jpg)

<br>

* [Compatibility](https://github.com/lyusupov/SoftRF/wiki/Retro-Edition-MkII#compatibility-1)
* [ADS-B Out remark](https://github.com/lyusupov/SoftRF/wiki/Retro-Edition-MkII#ads-b-out-remark)
* [Comparison](https://github.com/lyusupov/SoftRF/wiki/Retro-Edition-MkII#comparison)
* [Use cases](https://github.com/lyusupov/SoftRF/wiki/Retro-Edition-MkII#use-cases)
    * [Basic](https://github.com/lyusupov/SoftRF/wiki/Retro-Edition-MkII#basic)
    * [Wireless](https://github.com/lyusupov/SoftRF/wiki/Retro-Edition-MkII#wireless)
    * [UAV](https://github.com/lyusupov/SoftRF/wiki/Retro-Edition-MkII#uav)
    * [Live air traffic map](https://github.com/lyusupov/SoftRF/wiki/Retro-Edition-MkII#live-air-traffic-map)
* [Disclaimer](https://github.com/lyusupov/SoftRF/wiki/Retro-Edition-MkII#disclaimer)
* [Bill of materials](https://github.com/lyusupov/SoftRF/wiki/Retro-Edition-MkII#bill-of-materials)
    * [Required](https://github.com/lyusupov/SoftRF/wiki/Retro-Edition-MkII#required-1)
    * [Recommended](https://github.com/lyusupov/SoftRF/wiki/Retro-Edition-MkII#recommended-1)
<!--* [Quick start](https://github.com/lyusupov/SoftRF/wiki/Retro-Edition-MkII#quick-start)-->
* [Settings](https://github.com/lyusupov/SoftRF/wiki/Retro-Edition-MkII#settings)
* [Antennas](https://github.com/lyusupov/SoftRF/wiki/Retro-Edition-MkII#antennas)
* [LEDs](https://github.com/lyusupov/SoftRF/wiki/Retro-Edition-MkII#leds)
* [Power consumption](https://github.com/lyusupov/SoftRF/wiki/Retro-Edition-MkII#power-consumption)
* [Enclosure](https://github.com/lyusupov/SoftRF/wiki/Retro-Edition-MkII#enclosure)
* [Optional equipment](https://github.com/lyusupov/SoftRF/wiki/Retro-Edition-MkII#optional-equipment)
* [Links](https://github.com/lyusupov/SoftRF/wiki/Retro-Edition-MkII#additional-information-on-e80-900mbl-02)

<br>

**Retro Edition Mark II** is a successor of SoftRF [**Retro Edition**](https://github.com/lyusupov/SoftRF/wiki/Retro-Edition).

**Mark II** uses the same STMicroelectronics&#174; MCU ( STM32F103 ) as older **Retro Edition** does.
The STM32F103 microcontroller was quite popular between 2010 and 2020. That's why we call this design as **Retro**.

The **Retro MkII** is based on third-party's hardware - [**Ebyte&#174; E80-900MBL-02**](https://github.com/lyusupov/SoftRF/wiki/Retro-Edition-MkII#required-1) product, which is available for direct purchase from manufacturer at more or less reasonable price ( **10**+ USD ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg) ).<br>

![](https://www.cdebyte.com/Uploadfiles/Picture/2026-5-15/20265151648196861.jpg)

**Ebyte&#174; E80-900MBL-02** uses the most recent and advanced Semtech [**LR2021**](https://www.semtech.com/products/wireless-rf/lora-plus/lr2021) ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg) multi-band radio on the market
* sub-1 GHz band
* 2.1 GHz [S-band](https://en.wikipedia.org/wiki/S_band) 
* 2.4 GHz ISM band
* OOK modem @ 2 MBPS - [**ADS-B ES @ 1090 MHz**](https://github.com/lyusupov/SoftRF/wiki/SoftRF-LoRa-module#ads-b)  ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg)
* FSK modem @ 1041 KBPS - **ADS-B UAT @ 978 MHz**  ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg) ( needs for Semtech to fix issue  https://github.com/Lora-net/usp/issues/4 )

<img width="300" src="https://github.com/user-attachments/assets/3c6ccbb3-f5c8-40d4-8d4f-97f254246318" />

<br>
<br>

## Compatibility <sup>1</sup>

Type|Protocol|FLARM|OGN tracker|PilotAware|Skytraxx|SoftRF
---|---|---|---|---|---|---
Radio|FLARM AIR V7|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>|||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_yellow_32.png)</p>|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>
&nbsp;|<p align="center">1090&nbsp;ES<br>ADS-B</p>|||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)<sup>2</sup></p>
Data|FLARM NMEA|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>
&nbsp;|Garmin GDL90|||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>
&nbsp;|<p align="center">Dump1090 &nbsp;</p>|||||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>
&nbsp;|<p align="center">MAVLINK</p>|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>|||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>

<sup>1</sup> - it is necessary for a reader to sense the difference between statement "**compatible**"
and statement "**fully compatible**".<br>
&nbsp;&nbsp;&nbsp;&nbsp; SoftRF implements only a reasonable minimum of the protocols specs.
No "bells and whistles" so far.<br>
<sup>2</sup> - Reception of **DF17** traffic 'downlink' frames only.

> [!IMPORTANT]  
> Ebyte&#174;&nbsp;E80-900MBL-02 has very limited internal flash memory space - 128K bytes only.<br>
> Due to this constraint, default build of SoftRF firmware binary for **Retro Mark II** includes
> * 1090ES ( ADS-B @ 1090 MHz ) and
> * Legacy ( AIR V7 )
>
> radio protocols only.<br>
> Users who need other protocols should [build a custom firmware from source code](https://github.com/lyusupov/SoftRF/tree/master/software/firmware/source#stm32).

> [!TIP]  
> For the **Legacy** ( AIR V7 ) radio protocol to function properly it is required to [connect the **Retro Mk.II** board](https://github.com/lyusupov/SoftRF/blob/master/software/firmware/source/SoftRF/src/platform/iomap/Ebyte_E80_900MBL_02.h#L6-L8) with
> * ( NMEA ) GNSS module or
> * ( MAVLINK ) UAV autopilot

## ADS-B Out remark

No doubts that an amateur-built non-certified low-cost ADS-B transponder is possible.<br>
It was shown to public by our own "proof-of-concept" study for :
- 1090 ES (["ADSB-Out" GitHub project](https://github.com/lyusupov/ADSB-Out)) in 2017, and
- 978 UAT (["UAT-test-signal" GitHub project](https://github.com/lyusupov/UAT-test-signal)) in 2018 .

However, as a certified and instrument rated pilot with 20+ years of experience, in no way I will give a tool for every looser in the world, all he/she can afford is to spend 10 USD for the **Ebyte&#174; E80-900MBL-02**, to abuse the ADS-B technology and compromise my own flight safety and flight safety of every other air law abiding pilot.

SoftRF firmware does intentionally exclude every possibilities to transmit anything on 1090 MHz radio frequency.<br>
Any attempt to contribute the transmit feature into SoftRF from aside will be blocked at very early stage.

<br>

## Comparison

Edition|[Retro](https://github.com/lyusupov/SoftRF/wiki/Retro-Edition)|[ES](https://github.com/lyusupov/SoftRF/wiki/ES-Edition)|[Nano](https://github.com/lyusupov/SoftRF/wiki/Nano-Edition)&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg)|Retro Mk.II&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg)
---|---|---|---|---
Picture|![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/stm32_breadboard.jpg)|![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/ES-1.jpg)|![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Nano-1.jpg)|![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/Retro2-2.jpg)
First appearance|2019|2022|2025|2026
Manufacturer|you|[Great<br>Scott<br>Gadgets](https://greatscottgadgets.com/)|[RadioMaster<br>RC](https://radiomasterrc.com/)|[Ebyte](https://ebyteiot.com/)
SoC|STMicro<br>STM32F103|NXP<br>LPC4320|Espressif<br>ESP32-C3|STMicro<br>STM32F103
sub-1GHz radio|Semtech<br>SX1276|Maxim<br>Integrated<br>MAX2837 and<br>MAX5864|Semtech<br>LR1121&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg)|Semtech<br>LR2021&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg)
Protocols|AIR V6<br>OGNTP<br>FANET<br>P3I|ADS-B&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg)|AIR V7<br>OGNTP<br>FANET<br>P3I<br>ADS-L&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg)|ADS-B&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg)<br>AIR V7
Wi-Fi|||2.4 GHz<br>802.11bgn|
USB|2.0 device|2.0 device||CH340<br>USB to UART

<br>

### Summary

New **Retro Edition Mark II** ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg)
* uses the same SoC as [**Retro Edition**](https://github.com/lyusupov/SoftRF/wiki/Retro-Edition) ;
* can receive ADS-B traffic @ 1090 MHz like [**ES Edition**](https://github.com/lyusupov/SoftRF/wiki/ES-Edition) does ;
* compact enough to operate together with a UAV autopilot. This makes the device to be a good ADS-B receive add-on for [**Nano Edition**](https://github.com/lyusupov/SoftRF/wiki/Nano-Edition)

<br>

## Use cases

### Basic

Follow [these instructions](https://github.com/lyusupov/SoftRF/blob/master/software/firmware/binaries/README.md#e80-900mbl) to install SoftRF firmware binary into your **Retro Edition Mark II**.

The minimum list of hardware to start using the **Retro Mk.II** is:
* Ebyte E80-900MBL-02 ;
* USB OTG cable for your smartphone ;
* 1090 MHz antenna 

Default setting is to output air traffic data
* over USB
* with use of Garmin GDL90 protocol
* at 38400 bps rate ( 8N1 )

One can see GDL90 "Heartbeat" message on this screenshot right after completion of the boot sequence:

<img width="992" src="https://github.com/user-attachments/assets/66fd80a7-d432-4378-a0ad-e47d7ceead13" />

<br>
<br>

> [!IMPORTANT]
> Be aware, that when a GNSS module is not connected to Ebyte E80-900MBL - the SoftRF is unable to supply GDL90 **OwnShip Location Report** message. Your EFB software should use some other GNSS source to locate itself.

<br>

This is an example of settings for [**Avare** application](https://play.google.com/store/apps/details?id=com.ds.avare)

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/Retro2-3.jpg)

<br>

[**LK800** app](https://github.com/LK8000/LK8000) can also receive GDL90 air traffic from a USB source. Recommended version of the app is [**7.6.5**](https://github.com/LK8000/LK8000/releases/tag/7.6.5).

<img width="538" src="https://github.com/user-attachments/assets/32c0e8af-2541-41f8-a7a6-941b1d251b8f" />

<br>
<br>

Most recent versions of **XCSoar** app can read Garmin GDL90 data as well.

<img width="500" src="https://github.com/user-attachments/assets/ee78b7bc-963e-4096-acd4-85f6b58e3065" />

<br>
<br>

### Wireless

When USB connection to EFB software is unwise or impossible - one can use this **LilyGO&#174; T-Dongle** as a bridge from USB into Wi-Fi:

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/bom/t-dongle-1.jpg)

This Espressif ESP32-S2 SoC based device contains a Type-A connector that can operate in USB-OTG mode:

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/Retro2-8.jpg)

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/WebTop-16.jpg)

When **LilyGO&#174; T-Dongle** is driven by SoftRF [**WebTop USB**](https://github.com/lyusupov/SoftRF/wiki/WebTop-USB) firmware - it takes GDL90 messages from **Retro Mk.II** over USB, then transfers the data through Wi-Fi to a connected EFB software client.

### Network destination ports

Protocol|NMEA|GDL90|D1090
---|---|---|---
UDP|10110|4000|47909

<!--### Network source port

Protocol|NMEA|GDL90|D1090
---|---|---|---
TCP|2000||-->

> [!IMPORTANT]  
> The **WebTop** device can serve only one data protocol <!--and source --> / destination port at the same time.

<br>

This is an example of operation together with [**Avare** application](https://play.google.com/store/apps/details?id=com.ds.avare):

<p><img src="https://user-images.githubusercontent.com/5849637/167352786-9f39ece6-aa9e-42b9-a186-7bafe30af97e.jpg" width="360">&nbsp;<img src="https://user-images.githubusercontent.com/5849637/167352840-c44c72ed-8a93-411d-a958-a62e796e40a2.jpg" width="360"></p>

<br>
<br>

Here is another example of the use case with [**LK8000** application](https://github.com/LK8000/LK8000).

<p><img src="https://github.com/user-attachments/assets/0e6a7a3b-7ad4-4276-8bf9-bc85b9e2b7c1" width="360">&nbsp;<img src="https://github.com/user-attachments/assets/7f487e71-095a-456c-a5ca-187670928cc7" width="360"></p>

<br>
<br>

<!--<img width="540" height="1200" alt="Retro2-17" src="https://github.com/user-attachments/assets/0e6a7a3b-7ad4-4276-8bf9-bc85b9e2b7c1" />
<img width="540" height="1200" alt="Retro2-18" src="https://github.com/user-attachments/assets/7f487e71-095a-456c-a5ca-187670928cc7" />-->

One more known good app is [**kwikEFIS**](https://gitlab.com/ninelima/kwikEFIS).

<p><img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/Retro2-15.jpg" width="360">&nbsp;<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/Retro2-16.jpg" width="360"></p>

<br>
<br>

### UAV

Ebyte&#174; E80-900MBL-02 does not have any of 5V power pins exposed to the header(s).<br>
You need to solder this pin by yourself.

<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/Retro2-6.jpg" width="600">

<br>
<br>
<br>

Put a jumper between `GND` and `PC13` pins in order to enforce the **Retro Mk.II** device to enter into **UAV mode** on every boot.

<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/Retro2-4.jpg" width="600">

<br>
<br>
<br>

Apply the following wiring scheme

Autopilot<br>TELEM2|Ebyte&#174; E80-900MBL-02
---|---
VCC|5V
TX (OUT)|PB11
RX (IN)|DIO7 (PB10)
GND|GND

<br>

One can use this picture as an example.

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Retro2-5.jpg)

<br>

Data protocol|Baud rate
---|---
MAVLink 1.0|57600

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

When a signal is received from local air traffic, a corresponding icon is displayed in the **Mission Planner**:

<img src="https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Nano-6.jpg" width="800">

<br>
<br>

## Live air traffic map

The **Retro Mark II** can supply data to private or public **Live Traffic** resources.<br>
Most widely used data format for this purpose is **D1090**, also known as **AVR** or "raw ADS-B".

One needs to change the [device settings](https://github.com/lyusupov/SoftRF/wiki/Retro-Edition-MkII#settings) to select **D1090** as data output format.<br>
Next boot of the **Retro Mk.II** produces the following output over USB at 38400 bps rate ( 8N1 )

<img src="https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Retro2-13.jpg" width="800">

<br>
<br>

This is an example of instructions for Raspberry Pi

### Server

```
$ dump1090 --net-only --interactive
```

### Feed

```
$ stty -F /dev/ttyUSB0 38400 raw
$ cat /dev/ttyUSB0 | tee log.txt | nc -N localhost 30001
```

<br>

This is how **Live Traffic Map** looks in a web browser

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/Retro2-14.jpg)

<br>

## Disclaimer

SoftRF firmware for **Retro Edition Mark II** is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  

In general a lot of Chinese DIY electronics manufacturers are known to behave this way:
* sometimes they may not apply necessary **Q.C.** before releasing of a product from factory ;
* they may arbitrary change schematics and electronic components from one batch to the next one.

Author of SoftRF firmware:
* will reject any hardware related claims associated with Ebyte&#174; E80-900MBL-02 product. Ask for support from seller or manufacturer ;
* reserves the right to suspend or terminate support of Ebyte&#174; E80-900MBL-02 in the firmware at any time.

For the time being ( June'26 ) there were **no** critical hardware issues reported for current version of the Ebyte E80 product. However things my change over the time...<br>
If you have issues with bringing up your new Ebyte&#174; E80-900MBL-02 or just not happy with the product - be prepared to execute your Purchase Protection plan.

## Bill of materials

### Required

Number|Part|Qty|Picture|Source
---|---|---|---|--- 
1|Ebyte&#174;&nbsp;E80-900MBL-**02**<!--&nbsp;<sup>3</sup>-->|1|![](https://www.cdebyte.com/Uploadfiles/Picture/2026-5-15/2026515168531089.jpg)|[Ebyte&nbsp;Store](https://www.cdebyte.com/products/E80-900MBL-02)<br>[AliExpress 1](https://www.aliexpress.com/item/1005010455212023.html?gatewayAdapt=glo2rus&sku_id=12000058009180807)&nbsp;[2](https://www.aliexpress.com/item/1005012863308600.html?sku_id=12000059573676093)<br>[Amazon](https://www.amazon.es/EBYTE-distancia-agujero-industrial-E80-400M2212S/dp/B0H1QSYDP9?th=1)

<!--<sup>3</sup> - **868 MHz** variant is applicable for these world regions: **EU**, **RU**, **NZ**, **SA**, **IN** ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **915 MHz** - **US**, **CA**, **AU**, **KR**, **IL**.<br>-->

> [!IMPORTANT]  
> Make sure that you are ordering **-02** variant of Ebyte&#174; E80-900MBL device.<br>
> Earlier made **-01** variant uses previous Semtech LR1121 radio which is not able to receive ADS-B @ 1090 MHz. Driver for LR1121 radio is NOT included into SoftRF firmware for **Retro Edition MkII**.

<br>

### Recommended

Number|Part|Qty|Picture|Source
---|---|---|---|---
2|Antenna <br>1090 MHz|1|![](https://github.com/lyusupov/SoftRF/blob/master/documents/images/bom/ant1.jpg)|[AliExpress](https://www.aliexpress.com/item/1005010562378335.html)
3|Test Stand PCB Clip 2.54mm Spacing|1|![](https://ae04.alicdn.com/kf/S63719ca0867849e3a39b7fb300ea9d91U.jpg)|[AliExpress](https://s.click.aliexpress.com/e/_opokCJY)
4-A|DAPLink adapter|1|![](https://github.com/user-attachments/assets/b07e0d57-67ea-446f-a84f-52ca71c1fdea)|[AliExpress](https://www.aliexpress.com/item/1005009290921047.html) <!--(https://www.aliexpress.com/item/1005005885348084.html)-->
4-B|ST-LINK V2 adapter|1|![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/t-watch-lora-2.jpg)|[AliExpress](https://www.aliexpress.com/item/1005008965346915.html) <!--(https://s.click.aliexpress.com/e/_9GLP8Y)-->

<br>

<!--## Quick start

TBD

<br>-->

## Settings

[<img src="https://github.com/lyusupov/SoftRF/blob/master/documents/images/SoftRF_Tool-7.jpg" width="600" height="444">](https://github.com/lyusupov/SoftRF/wiki/SoftRF-Configuration-Tool)

Procedure of settings change is explained [here](https://github.com/lyusupov/SoftRF/wiki/Dongle-settings).<br>
Settings description is located [there](https://github.com/lyusupov/SoftRF/wiki/Settings).

> [!IMPORTANT]  
> Default build of SoftRF firmware binary for **Retro Mark II** includes
> * 1090ES (ADS-B @ 1090 MHz) and
> * Legacy (AIR V7)
>
> radio protocols only.<br>

> [!TIP]  
> One more third-party [**Online Tool**](https://gh4chris.github.io/SoftRF-online-configurator/) ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg) has been contributed recently.

If you are an application developer and you think about to add the **Retro** configuration menu into your software, please, use:
* [C/C++ header file](https://github.com/lyusupov/SoftRF/blob/master/software/app/interface/SoftRF.h) and

### Default settings

Protocol|Aircraft type
---|---
**1090ES** (ADS-B)|Glider

> [!IMPORTANT]  
> Default radio protocol setting for the **Retro Edition Mk.II** is **ADS-B**.<br>However, most of other SoftRF devices use **OGNTP** protocol as the default one.<br>Devices can "see" each other when they operate on the same radio protocol only !

> [!WARNING]  
> Current version of **SoftRF Tool** app is [unable to apply **1090ES** (ADS-B) protocol selection](https://github.com/lyusupov/SoftRF/wiki/SoftRF-Configuration-Tool#known-issues).<br>
> If you have accidentally changed the protocol to other one - you nay need to follow the [**On-line Settings method**](https://github.com/lyusupov/SoftRF/wiki/Dongle-settings) for the **1090ES** (ADS-B) protocol selection recovery.

<br>

## Antennas

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/Retro2-9.jpg)

<br>

915 MHz and 2.4 GHz antennas that come with the Ebyte&#174;&nbsp;E80-900MBL-02 are quite good for their original purpose.

<p><img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/Retro2-10.jpg" width="350">&nbsp;<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/Retro2-12.jpg" width="350"></p>

<br>

However, an ADS-B antenna _( purchased separately )_ performs much better for the 1090 MHz band.

<p><img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/Retro2-11.jpg" width="400"></p>

<br>

## LEDs

* steady red PWR LED indicates unit power on status ;
* blue LED1 blinks when the Retro MkII transmits a radio packet ;
* blue LED2 blinks when device receives a radio packet.

## Power consumption

Average current from 5 Volt source is 50 mA.

## Enclosure

When a basic cover from moisture, grease and dust is sufficient for you - it is quite typical to use a [heat shrink tube](http://s.click.aliexpress.com/e/BZ2bGfUG) for this purpose. Matching diameter of the tube for Ebyte E80 board is 35-40 mm.<br>

This is an example of [**Dongle Edition**](https://github.com/lyusupov/SoftRF/wiki/Dongle-Edition) - **Retro** will have a quite similar look.

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/t-motion-26.jpg)

<br>

## Optional equipment

### **SoftRF** [**WebTop USB**](https://github.com/lyusupov/SoftRF/wiki/WebTop-USB) (USB to Wi-Fi adapter)

<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/WebTop-8.jpg" width="500"><br>

<br>

## Additional information on E80 900MBL-02

1. [Ebyte&#174; E80-900MBL-02 User Manual](https://www.cdebyte.com/pdf-down.aspx?id=4396)
2. [Ebyte&#174; E80-900MBL-02 Schematics](https://www.cdebyte.com/pdf-down.aspx?id=4397)
3. [Ebyte&#174; E80-900MBL-02 Demo](https://www.cdebyte.com/pdf-down.aspx?id=4393)
4. [Ebyte&#174; E80-900M2212S module User Manual](https://www.cdebyte.com/pdf-down.aspx?id=4395)
