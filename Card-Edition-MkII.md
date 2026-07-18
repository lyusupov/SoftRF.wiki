* [Compatibility](https://github.com/lyusupov/SoftRF/wiki/Card-Edition-MkII#compatibility-1)
* [ADS-B Out remark](https://github.com/lyusupov/SoftRF/wiki/Card-Edition-MkII#ads-b-out-remark)
* [Card Mark II vs Card](https://github.com/lyusupov/SoftRF/wiki/Card-Edition-MkII#card-mark-ii-vs-card)
* [Disclaimer](https://github.com/lyusupov/SoftRF/wiki/Card-Edition-MkII#disclaimer)
* [Useful links](https://github.com/lyusupov/SoftRF/wiki/Card-Edition-MkII#additional-information-on-meshtracker-x1)

<br>

**Card Edition Mark II** is a direct successor of SoftRF [**Card Edition**](https://github.com/lyusupov/SoftRF/wiki/Card-Edition)&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg).

It is supposed to require minimal skills from a builder to begin with and gives an opportunity to evaluate if the SoftRF technology is appropriate for your needs.<br>

**Card Edition Mark II** is based upon a partner's hardware - [**Seeed SenseCAP MeshTracker X1**](https://github.com/lyusupov/SoftRF/wiki/Card-Edition-MkII#bill-of-materials) product, which is available for direct purchase from manufacturer at more or less reasonable price.

![](https://files.seeedstudio.com/wiki/SenseCAP/MeshTrackerX1/X1First.png)

**Seed&#174; MeshTracker X1** uses he most recent and advanced Semtech [**LR2021**](https://www.semtech.com/products/wireless-rf/lora-plus/lr2021) ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg) multi-band radio on the market
* sub-1 GHz band
* 2.1 GHz [S-band](https://en.wikipedia.org/wiki/S_band) 
* 2.4 GHz ISM band
* OOK modem @ 2 MBPS - [**ADS-B ES @ 1090 MHz**](https://github.com/lyusupov/SoftRF/wiki/SoftRF-LoRa-module#ads-b)  ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg)
* FSK modem @ 1041 KBPS - **ADS-B UAT @ 978 MHz**  ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg) ( needs for Semtech to fix issue  https://github.com/Lora-net/usp/issues/4 )

<img width="300" src="https://github.com/user-attachments/assets/3c6ccbb3-f5c8-40d4-8d4f-97f254246318" />

## Compatibility <sup>1</sup>

Type|Protocol|FLARM|OGN tracker|PilotAware|Skytraxx|SoftRF
---|---|---|---|---|---|---
Radio|FLARM AIR V7|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>|||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_yellow_32.png)</p>|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>
&nbsp;|<p align="center">OGNTP</p>||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>|||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>
&nbsp;|<p align="center">P3I</p>|||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>
&nbsp;|<p align="center">FANET+</p>||||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>
&nbsp;|<p align="center">1090&nbsp;ES<br>ADS-B</p>|||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)<sup>2</sup></p>||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)<sup>2</sup></p>
&nbsp;|<p align="center">SRD&nbsp;860<br>ADS-L</p>||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_yellow_32.png)</p>|||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_yellow_32.png)</p>
Data|FLARM NMEA|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>
&nbsp;|Garmin GDL90|||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>
&nbsp;|<p align="center">Dump1090 &nbsp;</p>|||||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>
<!-- &nbsp;|<p align="center">MAVLINK</p>|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>|||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p> -->

<sup>1</sup> - it is necessary for a reader to distinguish the difference between statement "**compatible**"
and statement "**fully compatible**".<br>
&nbsp;&nbsp;&nbsp;&nbsp; SoftRF implements only a reasonable minimum of the protocols specs.
No "bells and whistles" so far.<br>
<sup>2</sup> - Reception of **DF17** traffic 'downlink' frames only.

## ADS-B Out remark

No doubts that an amateur-built non-certified low-cost ADS-B transponder is possible.<br>
It was shown to public by our own "proof-of-concept" study for :
- 1090 ES (["ADSB-Out" GitHub project](https://github.com/lyusupov/ADSB-Out)) in 2017, and
- 978 UAT (["UAT-test-signal" GitHub project](https://github.com/lyusupov/UAT-test-signal)) in 2018 .

However, as a certified and instrument rated pilot with 20+ years of experience, in no way I will give a tool for every looser in the world, all he/she can afford is to spend 50 USD for the **Seed&#174; MeshTracker X1**, to abuse the ADS-B technology and compromise my own flight safety and flight safety of every other air law abiding pilot.

SoftRF firmware does intentionally exclude every possibilities to transmit anything on 1090 MHz radio frequency.<br>
Any attempt to contribute the transmit feature into SoftRF from aside will be blocked at very early stage.

<br>

## Card Mark II vs Card 


This is a picture of **Card Mk.II**&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg) _( left )_ and [**Card Classic**](https://github.com/lyusupov/SoftRF/wiki/Card-Edition) &nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg)  _( right )_ Editions, side by side.

<img width="700" src="https://github.com/user-attachments/assets/2b8fd929-ed6c-445a-a305-84161d7ba1c5" />

<br>
<br>

Edition|[Card](https://github.com/lyusupov/SoftRF/wiki/Card-Edition)&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg)|Card Mk II&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg)
---|---|---
First appearance|2024|2026
Manufacturer|Seeed Studio|Seeed Studio
SoC|Nordic nRF52840|Nordic nRF52840
QSPI flash memory|_not specified_ <sup>3</sup>|8 MB
sub-1GHz radio|Semtech LR1110|Semtech LR2021&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg)
sub-1GHz antenna|internal, PCB|internal, PCB
Battery|Li-Ion 700 mAh|Li-Ion 1100 mAh
GNSS receiver|Airoha AG3335|Airoha AG3335
GNSS band(s)|L1|L1&nbsp;+&nbsp;L5&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg)
USB|2.0 device|2.0 device
LED|green|red<br>green<br>blue
Button(s)|1 pc.|1 pc.
Buzzer|1 pc.|1 pc.
Haptic||1 pc.
Sensors|QMA6100P accelerometer<br>light<br>temperature|air pressure SPA06-003&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg)<br>_optional_ STMicroelectronics LSM6D IMU<br>_optional_ Bosch BMM350 magnetometer
Water and dust<br>resistance|[IP65](https://en.wikipedia.org/wiki/IP_code)|[IP66](https://en.wikipedia.org/wiki/IP_code)
Certificates|[FCC](https://fcc.report/FCC-ID/Z4T-T1000-E)&nbsp;&nbsp;[CE](https://files.seeedstudio.com/Seeed_Certificate/documents_certificate/114993369-CE.pdf)|TBD
Weight (g)|32|45
Thickness (mm)|6.5|8

<sup>3</sup> - QSPI flash memory is not reported in the Seeed T1000-E specs. However, some of the hardware revisions [may (or may not) have this feature](https://github.com/Seeed-Studio/Adafruit_nRF52_Arduino/blob/1.1.10/variants/Seeed_Tracker_T1000_E_LoRaWAN/variant.h#L69-L80) available ;<br>

<br>

## Disclaimer

Source code of SoftRF firmware for Card Edition Mark II is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.

Author of SoftRF firmware:
- will reject any hardware related claims associated with Seeed SenseCAP MeshTracker X1. Ask for support from seller or manufacturer ;
- reserves the right to suspend or terminate support of the MeshTracker X1 device in the firmware at any time.

For the time being ( Jul '26 ) there were **no** critical hardware issues reported for current version of the SenseCAP MeshTracker X1. However things my change over the time...<br>
If you have issues with bringing up your new MeshTracker X1 or just not happy with the device - be prepared to execute your Purchase Protection plan.

## Additional information on MeshTracker X1

1. [Seeed Studio MeshTracker X1 Wiki](https://wiki.seeedstudio.com/meshtracker_x1_intro/)


