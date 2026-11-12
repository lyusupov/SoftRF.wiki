**UPDATE**<br>

The SoftRF **Card Edition** device described on this page  was first introduced in **2024**.<br>
Today, in **2026**, there is a new [**Card Edition Mark III**](https://github.com/lyusupov/SoftRF/wiki/Card-Edition-MkIII) design available. It is way more advanced than the previous one.<br>

[<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/Card3-banner.jpg">](https://github.com/lyusupov/SoftRF/wiki/Card-Edition-MkIII)

Below is a complete description of older SoftRF **Card Edition** design which is still available on the market.

***

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Card-1.jpg)

* [Compatibility](https://github.com/lyusupov/SoftRF/wiki/Card-Edition#compatibility-1)
* [Certificates](https://github.com/lyusupov/SoftRF/wiki/Card-Edition#certificates)
* [Card vs Badge](https://github.com/lyusupov/SoftRF/wiki/Card-Edition#card-vs-badge)
* [Disclaimer](https://github.com/lyusupov/SoftRF/wiki/Card-Edition#disclaimer)
* [Bill of materials](https://github.com/lyusupov/SoftRF/wiki/Card-Edition#bill-of-materials)
* [Quick start](https://github.com/lyusupov/SoftRF/wiki/Card-Edition#quick-start)
* [Settings](https://github.com/lyusupov/SoftRF/wiki/Card-Edition#settings)
* [Antenna](https://github.com/lyusupov/SoftRF/wiki/Card-Edition#antenna)
* [LED](https://github.com/lyusupov/SoftRF/wiki/Card-Edition#led)
* [Buzzer](https://github.com/lyusupov/SoftRF/wiki/Card-Edition#buzzer)
* [Button](https://github.com/lyusupov/SoftRF/wiki/Card-Edition#button)
* [Bluetooth LE](https://github.com/lyusupov/SoftRF/wiki/Card-Edition#bluetooth-le)
* [Device Id](https://github.com/lyusupov/SoftRF/wiki/Card-Edition#device-id)
* [Battery life](https://github.com/lyusupov/SoftRF/wiki/Card-Edition#battery-life)
    * [Charging](https://github.com/lyusupov/SoftRF/wiki/Card-Edition#charging)
* [Optional equipment](https://github.com/lyusupov/SoftRF/wiki/Card-Edition#optional-equipment)
    * [SkyView](https://github.com/lyusupov/SoftRF/wiki/Card-Edition#skyview)
    * [WebTop](https://github.com/lyusupov/SoftRF/wiki/Card-Edition#webtop)
* [Useful links](https://github.com/lyusupov/SoftRF/wiki/Card-Edition#additional-information-on-t1000-e-tracker) 
* [Troubleshooting](https://github.com/lyusupov/SoftRF/wiki/Card-Edition#troubleshooting)

<br>

**Card Edition** is a variant of [SoftRF](https://github.com/lyusupov/SoftRF) DIY GA proximity awareness device been implemented in a small, lightweight credit card form factor.

It is supposed to require minimal skills from a builder to begin with and gives an opportunity to evaluate if the SoftRF technology is appropriate for your needs.<br>
<br>
The **Card** is based on third-party's hardware - [**Seeed SenseCAP T1000-E**](https://github.com/lyusupov/SoftRF/wiki/Card-Edition#bill-of-materials) tracker, which is available for direct purchase from manufacturer at more or less reasonable price (40+ USD).<br>

![](https://www.cnx-software.com/wp-content/uploads/2024/09/T1000-E-Tracker.jpg)

<br>

<img src="https://geekzona.ru/upload/iblock/472/a5tmejg1hsxnbbbqk3f8gbmmpb1hzwow/kupit-Figurka-Hot-Toys-MMS774-Terminator-2-T_1000-2.0-1_6-Scale-Collectible-Figure-1.jpg.webp" width="400">

<br>
<br>

**SenseCAP Card Tracker T1000-E** specifications:

* SoC – [Nordic Semiconductor nRF52840](https://www.nordicsemi.com/Products/Low-power-short-range-wireless/nRF52840)
    * CPU – 32-bit Cortex-M4 core with FPU running at 64 MHz
    * Flash – 1 MB
    * RAM – 256 kB RAM
    * Arm TrustZone Cryptocell 310 security subsystem
* Wireless
    * [Semtech LoRa Edge LR1110](https://www.semtech.com/products/wireless-rf/lora-edge/lr1110) Asset Management Platform
        * LoRa/(G)FSK Half-Duplex RF transceiver working in the 150 – 960MHz
        * 802.11b/g/n Wi-Fi ultra-low-power passive scanning
    * Bluetooth 5.x LE
    * Mediatek/Airoha AG3335 GNSS chip to provide high-precision positioning services
    * Antennas – Internal antennas for GNSS, LoRa, and WiFi/BLE
* Sensors
    * Temperature sensor with +/- 1°C accuracy, -20°C to +60°C measurement range
    * Light sensor from 0% (dark) to 100%
    * QMA6100P 3-axis IMU to detect movement
* Misc
    * 1x LED and 1x buzzer for status indication
    * 1x button for device operation
* Power
    * Input voltage – 4.7 to 5.5V DC via USB magnetic charging cable
    * Battery – 700 mAh rechargeable lithium battery
* Dimensions – 85 x 55 x 6.5mm
* Weight – 32 grams
* Temperature Range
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
No "bells and whistles" so far.

## Certificates

**Seeed SenseCAP T1000-E** has the following certificates of compliance :

* (EU) CE : [VERIFICATION OF CONFORMITY](https://files.seeedstudio.com/Seeed_Certificate/documents_certificate/114993369-CE.pdf)
* (US) FCC ID : [Z4T-T1000-E](https://fcc.report/FCC-ID/Z4T-T1000-E)

It means that this device is approved by corresponding agencies for:
- land use and
- with genuine factory firmware.

## Card vs Badge

This is a picture of [**Badge**](https://github.com/lyusupov/SoftRF/wiki/Badge-Edition) and **Card** Editions, side by side.

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Card-7.jpg)

<br>

Edition|[Badge](https://github.com/lyusupov/SoftRF/wiki/Badge-Edition)&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg)|Card
---|---|---
First appearance|2021|2024
Manufacturer|LilyGO|Seeed Studio
SoC|Nordic nRF52840|Nordic nRF52840
QSPI flash memory|2 MB|_not specified_ <sup>2</sup>
sub-1GHz radio|Semtech SX1262|Semtech LR1110&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg)
sub-1GHz antenna|external, SMA|internal, PCB
NFC antenna|internal, PCB|
Battery|Li-Ion 850 mAh|Li-Ion 700 mAh
GNSS receiver|HZM AT6558|Airoha AG3335
Display|1.54" e-Paper with backlight&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg)|
USB|2.0 device|2.0 device
LED|`visible` - red, green, blue<br>`obscured` - CHARGE, GNSS PPS|green<br><!--red <sup>3</sup>-->
Buttons|2 pcs.|1 pc.
Buzzer||1 pc.
Sensors|touch<br>air pressure Bosch BME280&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg)<br>_optional_ TDK MPU-9250 IMU<br>_optional_ [TDK ICM-20948 IMU](https://lilygo.cc/products/t-icm-20948)<br>_optional_ [Bosch &nbsp;&nbsp; BHI260 IMU](https://lilygo.cc/products/t-bhi260ap)|QMA6100P accelerometer<br>light<br>temperature
Expansion|[power and GPIO adapter&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg)](https://github.com/lyusupov/SoftRF/wiki/Badge-Edition.-Expansion-module)|
Water and dust<br>resistance||[IP65](https://en.wikipedia.org/wiki/IP_code)&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg)
Certificates|[FCC](https://fccid.io/2ASYE-T-ECHO)&nbsp;&nbsp;[CE](https://cdn.shopify.com/s/files/1/0617/7190/7253/files/T-ECHO-CE.pdf?v=1678678124)|[FCC](https://fcc.report/FCC-ID/Z4T-T1000-E)&nbsp;&nbsp;[CE](https://files.seeedstudio.com/Seeed_Certificate/documents_certificate/114993369-CE.pdf)
Weight (g)|74|32&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg)
Thickness (mm)|24.3|6.5&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg)

<sup>2</sup> - QSPI flash memory is not reported in the Seeed T1000-E specs. However, some of the hardware revisions [may (or may not) have this feature](https://github.com/Seeed-Studio/Adafruit_nRF52_Arduino/blob/1.1.10/variants/Seeed_Tracker_T1000_E_LoRaWAN/variant.h#L69-L80) available ;<br>
<!--<sup>3</sup> - recent [SenseCAP T1000-**E for LoRaWAN**](https://www.seeedstudio.com/SenseCAP-Card-Tracker-T1000-E-for-LoRaWAN-p-6408.html) may have red LED as well-->

<br>

## Disclaimer

Source code of SoftRF firmware for Card Edition is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.

Author of SoftRF firmware:
- will reject any hardware related claims associated with Seeed SenseCAP T1000-E tracker. Ask for support from seller or manufacturer ;
- reserves the right to suspend or terminate support of the T1000-E device in the firmware at any time.

For the time being ( Oct '24 ) there were **no** critical hardware issues reported for current version of the SenseCAP T1000-E tracker. However things my change over the time...<br>
If you have issues with bringing up your new T1000-E or just not happy with the device - be prepared to execute your Purchase Protection plan.

## Bill of materials

Number|Part|Qty|Picture|Source
---|---|---|---|--- 
1|Seeed<br>SenseCAP<br>**T1000-E**&nbsp;<sup>4</sup><br>tracker<br>**for Meshtastic**|1|![](https://www.cnx-software.com/wp-content/uploads/2024/09/T1000-E-Tracker.jpg)|[AliExpress<br>&nbsp;1](https://s.click.aliexpress.com/e/_DEkUvtj)&nbsp;[2](https://www.aliexpress.com/item/1005008285553299.html)&nbsp;[3](https://www.aliexpress.com/item/1005009577853061.html)<br>[Seeed&nbsp;Store&nbsp;1](https://www.seeedstudio.com/SenseCAP-Card-Tracker-T1000-E-for-Meshtastic-p-5913.html)<!--&nbsp;[2](https://www.seeedstudio.com/SenseCAP-Card-Tracker-T1000-E-for-LoRaWAN-p-6408.html)-->

> [!IMPORTANT]
> <sup>4</sup> - Seeed Studio SenseCAP T1000-A, -B, -C and -D products are using different hardware and therefore NOT supported by SoftRF project !<br>
> Please, double check that you are ordering right **T1000-E for Meshtastic** model.

<!-- > [!NOTE]  
> Effective from Spring of year 2025, Seeed Studio has started to ship [SenseCAP T1000-**E for LoRaWAN**](https://www.seeedstudio.com/SenseCAP-Card-Tracker-T1000-E-for-LoRaWAN-p-6408.html) product. This device basically uses the same hardware as "Meshtastic" variant. --><!--_(plus one red LED)_--><!--It is expected to work with SoftRF as well.-->

<br>

## Quick start

Use [**these instructions**](https://github.com/lyusupov/SoftRF/wiki/Card-Edition.-Quick-start) to start operating with your delivered **Card** device.<br>

<br>

> [!TIP]
> If you are not certain that you can manage to install the SoftRF firmware into your **Card Edition** successfully - you may consider to try another SoftRF device. The [**Pocket Edition**](https://github.com/lyusupov/SoftRF/wiki/Pocket-Edition)&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg) is very similar to the **Card** one but needs much lesser of user experience to succeed.

[<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/Pocket-banner.jpg">](https://github.com/lyusupov/SoftRF/wiki/Pocket-Edition)

<br>

## Settings

[<img src="https://github.com/lyusupov/SoftRF/blob/master/documents/images/SoftRF_Tool-7.jpg" width="600">](https://github.com/lyusupov/SoftRF/wiki/SoftRF-Configuration-Tool)

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/Card-6.jpg)

Procedure of settings change is explained [on this page](https://github.com/lyusupov/SoftRF/wiki/Badge-settings).

Basic (radio) settings description is located [here](https://github.com/lyusupov/SoftRF/wiki/Settings).<br>

> [!IMPORTANT]  
> EASA **ADS-L** radio protocols selection is not applicable with current version of **SoftRF Tool** app for Android - use
> * [**SoftRF Configurator**](https://github.com/egzumer/softrf_configurator) app or
> * [**Online Tool**](http://soaringweather.no-ip.info/SoftRF/basic.html) method instead.

### Default settings

Protocol|Aircraft type
---|---
FANET|Paraglider

If you are an application developer and you think about to add the **Card** configuration menu into your software, please, use:
* [C/C++ header file](https://github.com/lyusupov/SoftRF/blob/master/software/app/interface/SoftRF.h) 
<!--and
* [example of usage](https://github.com/lyusupov/SoftRF/blob/master/software/firmware/source/SkyWatch/NMEAHelper.cpp#L467) (in **SkyWatch**) -->

## Antenna

[Built-in sub-1GHz antenna specs](https://fcc.report/FCC-ID/Z4T-T1000-E/7672569.pdf) are available in the [FCC report](https://fcc.report/FCC-ID/Z4T-T1000-E).

## LED

Green LED indicates unit power on status.<br>
Flashing green LED indicates low battery charge level.

<!-- > [!NOTE]  
> Recent Seeed Studio [SenseCAP T1000-**E for LoRaWAN**](https://www.seeedstudio.com/SenseCAP-Card-Tracker-T1000-E-for-LoRaWAN-p-6408.html) product has an extra [red LED to indicate charging status](https://wiki.seeedstudio.com/get_started_with_lorawan_tracker/#led).-->

## Buzzer

The buzzer makes a four-tone sound at boot time to indicate completion of initialization sequence.

It plays a short melody at very first GNSS fix. A positive GNSS fix is required to start transmitting of radio packets and to decode received ones properly.

When air traffic situation needs attention from a pilot - the **Card** makes one tone beep.

## Button

When unit is **Off**:<br>
- press and release the button to turn the unit **On**.

When unit is **On**:<br>
- press, keep holding for 2 seconds then release the button to turn the unit **Off**.

> [!IMPORTANT]
> The **Off** button function has no effect until completion of boot sequence indicated by the buzzer sound.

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

This is a list of mobile applications that are known good to operate with the **Card Edition** over Bluetooth LE:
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

## Device Id

When a user wants to register a SoftRF device in OGN or other aircrafts database - it's Id can be obtained with assistance of **SoftRF Tool** application.

Protocol|Id
---|---
OGNTP<br>Legacy<br>P3I<br>ADS-L<br>PRoL|![](https://github.com/user-attachments/assets/4e81e60c-1ebc-4737-a7a8-c7030908b6f4)
FANET|![](https://github.com/user-attachments/assets/b664d0f3-2e45-4f76-a66b-86de369a54c9)

<br>

## Battery life

Current consumption from 3.7 Volt battery:

Mode|Average current
---|--- 
Active|<p align="center">40 mA</p>
Sleep&nbsp;<sup>6</sup>|<p align="center">0.02 mA</p>

<sup>6</sup> - the value may vary depending on the firmware version

<br>

This screenshot is a courtesy of Seeed Studio Lab.


<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/Card-2.png" width="800">

<br>
<br>

Operating time from a full charge depends on your actual battery capacity.

When battery charge level is getting low - the green LED will start flashing to indicate that charging is necessary.<br>
When battery charge level is almost "zero" - the **Card** will enter into low power (`deep sleep`) mode.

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

<!-- > [!NOTE]  
> Recent Seeed Studio [SenseCAP T1000-**E for LoRaWAN**](https://www.seeedstudio.com/SenseCAP-Card-Tracker-T1000-E-for-LoRaWAN-p-6408.html) product has an extra [red LED to indicate charging status](https://wiki.seeedstudio.com/get_started_with_lorawan_tracker/#led)  when the device is connected to a charger while in **Sleep** state.-->

<br>

## Optional equipment

### SkyView

[**SkyView EZ**](https://github.com/lyusupov/SoftRF/wiki/SkyView-EZ) ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg) is a DIY companion device for **SoftRF Card Edition**.<br>
Recommended connection method is Bluetooth LE.

<br>

<p>&nbsp;&nbsp;&nbsp;<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/skyview-29-holder.jpg" height="296" width="243"></p>

<br>

[**SkyView Pico**](https://github.com/lyusupov/SoftRF/wiki/SkyView-Pico)

<p>&nbsp;&nbsp;&nbsp;<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/skyview-46.jpg" height="347" width="243"></p>

<br>

### WebTop

**SoftRF** [**WebTop USB**](https://github.com/lyusupov/SoftRF/wiki/WebTop-USB) (USB to Wi-Fi adapter)

<p><img src="https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Card-9.jpg" height="331">&nbsp;&nbsp;<img src="https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Card-10.jpg" height="331"></p>

<br>

<img src="https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Card-11.jpg" width="400">

<br>

## 3D Accessories

[**Dock**](https://www.printables.com/model/1022239-seeed-sensecap-t1000-dock)

<img src="https://media.printables.com/media/prints/1022239/images/7762626_19f091bd-6262-4e13-8153-4bc9e78278cb_6d1be72d-d107-4435-bb4f-92d4a1c183b4/thumbs/inside/1600x1200/jpg/107-img_1071.webp" width="400"><br>

[**Frame**](https://www.printables.com/model/1069177-seeed-studio-sensecap-t1000-e-caseframeholder)

<img src="https://media.printables.com/media/prints/1069177/images/8090302_1101bc2e-ac13-4d12-83ac-f5b691d1e70f_da571c39-673b-4f28-8851-255492afb4ba/thumbs/inside/1600x1200/jpg/p_20241111_124313.webp" width="400"><br>

[**Holster**](https://www.printables.com/model/1070854-holster-for-seeed-studio-t1000-e-meshtastic-tracke)

<img src="https://media.printables.com/media/prints/1070854/images/8102520_36e1eb5f-c692-4ce8-817c-b074fe51f542_5787b8db-163a-4535-a59f-abc128feba6d/thumbs/inside/1600x1200/jpg/img_5162.webp" width="400">

<br>

## Additional information on T1000-E Tracker

1. [Seeed Studio T1000-E Wiki](https://wiki.seeedstudio.com/t1000_e_intro/)
2. [Meshtastic T1000-E Wiki](https://meshtastic.org/docs/hardware/devices/seeed-studio/sensecap/card-tracker/)
3. [Seeed Studio's post in X.com](https://x.com/seeedstudio/status/1855923772299284716)
4. [T1000-E Tracker Teardown video](https://www.youtube.com/watch?v=MyCKTc709Jw)
5. [winch dropchute location marker video](https://www.youtube.com/watch?v=Oo-MjQjfS0w) , [Safesky forum thread](https://forum.safesky.app/t/zichtbare-dropchute-tijdens-lieren-met-sensecap-t1000e-softrf/2122)

<br>

## Troubleshooting

1. If you are in doubts that your device powers up properly - you can monitor the boot sequence with [USB cable connection](https://googlechromelabs.github.io/serial-terminal/) ( **38400, 8N1** ).<br>
   This is how a good boot log looks like:

<img width="800" src="https://github.com/user-attachments/assets/1e807165-9dbd-4475-beb3-2cc0236d91fe" />

<br>
<br>

2. If USB bootloader located in nRF52840 MCU's internal flash memory gets corrupt - the device appears as a 'bricked' one.

   Seeed Studio uses transparent plastic casing and Serial Wire Debug (SWD) 2.54 mm spaced pads on the PCB.

<br>

<img src="https://github.com/user-attachments/assets/1131ef56-f8ac-4790-8bfd-80e6a4b61b41" width="400">
<!-- <img src="https://github.com/user-attachments/assets/d30500cb-1031-4994-acc1-868da3f3034a" width="800"> -->

<br>
<br>

If necessary, one can
* use a Dremel tool to remove some plastic in order to get access to the SWD pads
* repair the bootloader by means of a DAPLink adapter
* fix the plastic hole by Scotch tape

<br>

A properly set nRF52840 internal flash memory layout should look like this:

<img src="https://github.com/user-attachments/assets/5d7b442d-dfee-4a1b-b2b7-b2afcf88df80" />

<br>
<br>

### Tools

Number|Part|Qty|Picture|Source
---|---|---|---|--- 
2|Test Stand PCB Clip 2.54mm Spacing|1|![](https://ae04.alicdn.com/kf/S63719ca0867849e3a39b7fb300ea9d91U.jpg)|[AliExpress](https://s.click.aliexpress.com/e/_opokCJY)
3|DAPLink adapter|1|![](https://github.com/user-attachments/assets/b07e0d57-67ea-446f-a84f-52ca71c1fdea)|[AliExpress](https://www.aliexpress.com/item/1005009290921047.html)
