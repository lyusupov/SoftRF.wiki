
* [Compatibility](https://github.com/lyusupov/SoftRF/wiki/Card-Edition#compatibility-1)
* [Certificates](https://github.com/lyusupov/SoftRF/wiki/Card-Edition#certificates)
* [Disclaimer](https://github.com/lyusupov/SoftRF/wiki/Card-Edition#disclaimer)

![](https://www.cnx-software.com/wp-content/uploads/2024/09/T1000-E-Tracker.jpg)

**SenseCAP Card Tracker T1000-E** specifications:

* SoC – [Nordic Semiconductor nRF52840](https://www.cnx-software.com/2016/12/07/nordic-semi-unveils-nrf52840-bluetooth-5-ready-soc-and-development-kit/)
    * CPU – 32-bit Cortex-M4 core with FPU running at 64 MHz
    * Flash – 1 MB
    * RAM – 256 kB RAM
    * Arm TrustZone Cryptocell 310 security subsystem
* Wireless
    * [Semtech LoRa Edge LR1110](https://www.cnx-software.com/2020/02/29/semtech-lora-edge-uses-lr1110-single-chip-with-lora-wifi-and-gnss/) Asset Management Platform
        * LoRa/(G)FSK Half-Duplex RF transceiver working in the 150 – 960MHz; compatible with LoRaWAN 1.0.4 standard
GNSS (GPS/ BeiDou) low-power scanning
        * 802.11b/g/n Wi-Fi ultra-low-power passive scanning
        * Bluetooth 5.1 LE for initial configuration (via nRF52840)
    * Mediatek AG3335 GPS chip to provide high-precision positioning services.
    * Antennas – Internal antennas for GNSS, LoRa, and WiFi/BLE

* Sensors
    * Temperature sensor with +/- 1°C accuracy, -20°C to +60°C measurement range
    * Light sensor from 0% (dark) to 100%
    * 3-axis IMU to detect movement
* Misc
    * 1x LED and 1x buzzer for status indication.
    * 1x button for device operation.
* Power
    * Input voltage – 4.7 to 5.5V DC via USB magnetic charging cable
    * Battery – 700mAh rechargeable lithium battery with periodic uplink battery level monitoring
* Dimensions – 85 x 55 x 6.5mm
* Weight – 32 grams
Temperature Range
    * Operating : -20°C to +60°C
    * Charging Temperature: 0 to +45°C
* Operating Humidity – 5% – 95% (No condensation)
* IP Rating – IP65 dust and water resistance
* Certifications – CE/FCC


![](https://www.cnx-software.com/wp-content/uploads/2024/09/Tracker-T1000-E-specification.jpg)

<br>

## Compatibility <sup>1</sup>

Type|Protocol|FLARM|OGN tracker|PilotAware|Skytraxx|SoftRF
---|---|---|---|---|---|---
Radio|FLARM AIR V6|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>|||<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_yellow_32.png)</p>|<p align="center">![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/check-mark_32.png)</p>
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

Effective from September 19th of year 2024 the **Seeed SenseCAP T1000-E** has the following certificate of compliance :

* (US) FCC ID : [Z4T-T1000-E](https://fcc.report/FCC-ID/Z4T-T1000-E)

## Disclaimer

Source code of SoftRF firmware for Card Edition is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.

Author of SoftRF firmware:
- will reject any hardware related claims associated with Seeed SenseCAP T1000-E tracker. Ask for support from seller or manufacturer ;
- reserves the right to suspend or terminate support of the T1000-E device in the firmware at any time.

For the time being ( Oct '24 ) there were **no** critical hardware issues reported for current version of the SenseCAP T1000-E tracker. However things my change over the time...<br>
If you have issues with bringing up your new T1000-E or just not happy with the device - be prepared to execute your Purchase Protection plan.

