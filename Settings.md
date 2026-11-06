### Mode

&nbsp;&nbsp;&nbsp;&nbsp; **Normal** - Regular operation. GNSS module is in use as a source of positional information ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **Bridge** &nbsp; - Raw data RF packets forwarding to and from a Wi-Fi client's application ( [Emulator](https://github.com/lyusupov/SoftRF/tree/master/software/app/Emulator) ) ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **UAV** &nbsp;&nbsp;&nbsp;&nbsp; - for use with MAVLINK 1.0 compatible autopilot .<br>

### Protocol <sup>1</sup>

&nbsp;&nbsp;&nbsp;&nbsp; **Legacy** <sup>2</sup> - [Air V6](https://pastebin.com/YK2f8bfm) (2015/18) or [V7](https://pastebin.com/YB1ppAbt) (2024) ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg);<br>
&nbsp;&nbsp;&nbsp;&nbsp; **OGNTP** &nbsp; - [OGN Tracking Protocol](http://wiki.glidernet.org/ogn-tracking-protocol) ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **P3I** &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; - [PilotAware](https://global-uploads.webflow.com/5d56c24810fbfdbe08b488cd/5fce83cb59b87b89c2407997_Protocol.pdf) <!-- (http://www.pilotaware.com/wp-content/uploads/2017/03/Protocol.pdf)--> @ 869.525 MHz ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **FANET** <sup>3</sup>&nbsp; - [Skytraxx](https://raw.githubusercontent.com/3s1d/fanet-stm32/master/Src/fanet/radio/protocol.txt) ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **UAT** <sup>4</sup> &nbsp;&nbsp;&nbsp;&nbsp; - [ADS-B @ 978 MHz](https://en.wikipedia.org/wiki/Automatic_dependent_surveillance_%E2%80%93_broadcast#Universal_Access_Transceiver_(UAT)) ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **1090ES** <sup>5</sup> - [ADS-B @ 1090 MHz](https://en.wikipedia.org/wiki/Automatic_Dependent_Surveillance%E2%80%93Broadcast#1090_MHz_extended_squitter) ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **ADS-L** &nbsp;&nbsp;&nbsp; - [EASA ADS-L SRD-860 M-Band Issue 1](https://www.easa.europa.eu/en/downloads/137503/en) ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg);<br>
&nbsp;&nbsp;&nbsp;&nbsp; **APRS** <sup>6</sup> &nbsp;&nbsp; - [Automatic Packet Reporting System](https://en.wikipedia.org/wiki/Automatic_Packet_Reporting_System) ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **PRoL** &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; - [APRS via LoRa](https://www.lora-aprs.info/) @ 433.775 MHz.<br>

<sup>1</sup> - protocol selection is available for Semtech SX1276 / SX1262 / LR11XX / LR2021 ( [SoftRF LoRa](https://github.com/lyusupov/SoftRF/wiki/SoftRF-LoRa-module), [Prime MkII](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkII), [Dongle](https://github.com/lyusupov/SoftRF/wiki/Dongle-Edition), [Mini](https://github.com/lyusupov/SoftRF/wiki/Mini-Edition), [Badge](https://github.com/lyusupov/SoftRF/wiki/Badge-Edition), [Academy](https://github.com/lyusupov/SoftRF/wiki/Academy-Edition), [Lego](https://github.com/lyusupov/SoftRF/wiki/Lego-Edition), [Balkan](https://github.com/lyusupov/SoftRF/wiki/Balkan-Edition), [Prime MkIII](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkIII), [Midi](https://github.com/lyusupov/SoftRF/wiki/Midi-Edition), [Eco](https://github.com/lyusupov/SoftRF/wiki/Eco-Edition) , etc ) or Texas Instruments CC1352 ( [Uni](https://github.com/lyusupov/SoftRF/wiki/Uni-Edition) ) radios only ;<br>
<sup>2</sup> - **Legacy** is the only protocol available for nRF905 radio. It is active by default in this case ;<br>
<sup>3</sup> - **FANET** protocol is not applicable for CC1352 ( [Uni](https://github.com/lyusupov/SoftRF/wiki/Uni-Edition) ) radio ;<br>
<sup>4</sup> - **UAT** protocol selection is applicable for CC1352 ( [Uni](https://github.com/lyusupov/SoftRF/wiki/Uni-Edition) ) and LR2021 ( [Card 3](https://github.com/lyusupov/SoftRF/wiki/Card-Edition-MkIII) , [Prime 4](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkIV) ) radios only ;<br>
<sup>5</sup> - **1090ES** protocol selection is applicable for SDR ( [ES Edition](https://github.com/lyusupov/SoftRF/wiki/ES-Edition) ) and LR2021 ( [Retro 2](https://github.com/lyusupov/SoftRF/wiki/Retro-Edition-MkII) , [Card 3](https://github.com/lyusupov/SoftRF/wiki/Card-Edition-MkIII) , [Prime 4](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkIV) ) radios only ;<br>
<sup>6</sup> - **APRS** protocol selection is applicable for SA868 ( [Ham Edition](https://github.com/lyusupov/SoftRF/wiki/Ham-Edition) ) radio only.

Protocol|sub-1GHz Band
---|--
Legacy|M
OGNTP|M
FANET|M
ADS-L|M<!--or O-->
P3I|O
APRS|VHF or UHF
PRoL|UHF

<br>

### Region <sup>7</sup>

<!--&nbsp;&nbsp;&nbsp;&nbsp; **AUTO** <sup>8</sup> - Auto-select regional RF ISM band settings based on your current GNSS location ;<br>-->
<!--&nbsp;&nbsp;&nbsp;&nbsp; **EU** &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; - Europe (and United Kingdom). Applicable for: **Legacy**, **OGNTP**, **FANET**, **ADS-L** _(868.2 MHz band)_ and **P3I** _(869.525 MHz band)_;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **RU** &nbsp;&nbsp;&nbsp;&nbsp; - Russia, 868.8 MHz band ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **CN** &nbsp;&nbsp;&nbsp;&nbsp; - China, 470 MHz band ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **US/CA** - USA and Canada, 915 MHz band ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **NZ** &nbsp;&nbsp;&nbsp;&nbsp; - New Zealand, 869.25 MHz band ;<br>-->
<!--&nbsp;&nbsp;&nbsp;&nbsp; **UK** &nbsp;&nbsp;&nbsp;&nbsp; - United Kingdom (and Europe), 869.52 MHz band. Applicable for: **P3I** radio protocol only ;<br>-->
<!--&nbsp;&nbsp;&nbsp;&nbsp; **AU** &nbsp;&nbsp;&nbsp;&nbsp; - Australia, 921 MHz band ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **IN** &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; - India, 866 MHz band ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **KR** &nbsp;&nbsp;&nbsp;&nbsp; - South Korea, 920.9 MHz band ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **IL** &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; - Israel, 916.2 MHz band.<br>-->

Code|Region|M-Band<br>MHz|O-Band<br>MHz
---|---|---|--
**EU**|Europe (and United Kingdom)|868.2|869.525
**RU**|Russia|868.8|N/A
**CN**|China|470|N/A
**US/CA**|USA and Canada|915|N/A
**NZ**|New Zealand|869.25|N/A
**AU**|Australia|921|N/A
**IN**|India|866|N/A
**KR**|South Korea|920.9|N/A
**IL**|Israel|916.2|N/A

<sup>7</sup> - the region selection is applicable for ISM band radio protocols only. For North America ADS-B UAT (978 MHz) and worldwide ADS-B 1090ES (1090 MHz) ones - your are safe to leave the region value intact ;<br>
<!--<sup>8</sup> - it is **not recommended** to use AUTO region setting right now. It may not work as expected.-->

> [!IMPORTANT]  
> 1) [**FANET** protocol frequency and bandwidth](https://github.com/3s1d/fanet-stm32/blob/master/Src/fanet/radio/protocol.txt#L23)
>
> Region|MHz|BW (KHz)
> ---|---|---
> Europe , Russia , New Zealand|868.2|250
> US/CA , Australia|920.8|500
> India|866.2|250
> Israel|918.5|125
> South Korea|923.2|125
>
> 2) the [**Ham Edition**](https://github.com/lyusupov/SoftRF/wiki/Ham-Edition) uses different ([APRS](https://en.wikipedia.org/wiki/Automatic_Packet_Reporting_System)) frequency per region assignment:
>
> Region|VHF (MHz)|UHF (MHz)
> ---|---|---
> Europe|144.8|432.5
> Australia|145.175|439.1
> New Zealand|144.575|432.575
> US|144.39|445.925
> China|144.64|
> South Korea|144.62|
>
> &nbsp;&nbsp;&nbsp;&nbsp; VHF band is the SoftRF firmware default setting for T-TWR Plus **V2.0** ;<br>
> &nbsp;&nbsp;&nbsp;&nbsp; UHF band can be assigned through [**settings.json**](https://github.com/lyusupov/SoftRF/wiki/Ham-Edition#settings) file only.

### Aircraft type

Your aircraft type.

&nbsp;&nbsp;&nbsp;&nbsp; **Glider** <br>
&nbsp;&nbsp;&nbsp;&nbsp; **Towplane** <br>
&nbsp;&nbsp;&nbsp;&nbsp; **Powered** <br>
&nbsp;&nbsp;&nbsp;&nbsp; **Jet** <br>
&nbsp;&nbsp;&nbsp;&nbsp; **Helicopter** <br>
&nbsp;&nbsp;&nbsp;&nbsp; **UAV** <br>
&nbsp;&nbsp;&nbsp;&nbsp; **Hangglider** <br>
&nbsp;&nbsp;&nbsp;&nbsp; **Paraglider** <br>
&nbsp;&nbsp;&nbsp;&nbsp; **Parachute** <br>
&nbsp;&nbsp;&nbsp;&nbsp; **Balloon** <br>
&nbsp;&nbsp;&nbsp;&nbsp; **Static** <br>

### Alarm trigger

&nbsp;&nbsp;&nbsp;&nbsp; **None** &nbsp;&nbsp;&nbsp;&nbsp; - do not issue any alarms ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **Distance** - issue a NMEA ($PFLAA) alarm sentence when traffic is in close proximity ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **Vector** &nbsp;&nbsp; - issue a NMEA ($PFLAA) alarm sentence when traffic is short on intersecting course.<br>

### Tx Power

&nbsp;&nbsp;&nbsp;&nbsp; **Full** - transmit position beacons at rated power **(limited by [regional](https://github.com/lyusupov/SoftRF/wiki/Settings#region-6) regulations)** ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **Low** - transmit position beacons at 2 dBm or less ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **Off** &nbsp; - disable transmitter.<br>

### Volume

Control for volume level of built-in speaker / buzzer available on some SoftRF Edition's, such as [**Standalone**](https://github.com/lyusupov/SoftRF/wiki/Standalone-Edition) , [**Card**](https://github.com/lyusupov/SoftRF/wiki/Card-Edition) , [**Handheld**](https://github.com/lyusupov/SoftRF/wiki/Handheld-Edition) and [**Gizmo**](https://github.com/lyusupov/SoftRF/wiki/Gizmo-Edition)

&nbsp;&nbsp;&nbsp;&nbsp; **Loud** <br>
&nbsp;&nbsp;&nbsp;&nbsp; **Low** <sup>9</sup><br>
&nbsp;&nbsp;&nbsp;&nbsp; **Off** <br>

<sup>9</sup> - Low volume level is applicable for ESP32 platform only.

### LED ring direction

Applicable for [**Standalone Edition**](https://github.com/lyusupov/SoftRF/wiki/Standalone-Edition) only.

&nbsp;&nbsp;&nbsp;&nbsp; **CoG Up** &nbsp;&nbsp; - your aircraft's course over the ground is up ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **North Up** - GNSS North is up ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **Off** &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; - disable LED ring operation.<br>

### Built-in Bluetooth <sup>10</sup>

&nbsp;&nbsp;&nbsp;&nbsp; **Off** - disable built-in Bluetooth operation ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **SPP** - operate the Bluetooth in Serial Port Profile mode ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **LE** &nbsp;<sup>11</sup> - operate the Bluetooth in Low Energy "Serial port emulation" mode (compatible with HM-10 module, and with XCSoar and LK8000 software as well).<br>

<sup>10</sup> - mode selection is available for SoftRF firmware running on ESP32, ESP32-S3, ESP32-C3 and ESP32-C6 platforms only. ESP32 can do either Bluetooth SPP or LE ; ESP32-S3, ESP32-C3 and ESP32-C6 can operate in LE mode only.<br>
<sup>11</sup> - LE mode may not work properly with iOS devices.

### NMEA sentences

&nbsp;&nbsp;&nbsp;&nbsp; **GNSS** &nbsp;&nbsp;&nbsp;&nbsp; - enable or disable NMEA GNSS sentences ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **Private** &nbsp;&nbsp; - enable or disable SoftRF private NMEA sentences. Applicable for UART port only ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **Legacy** &nbsp;&nbsp; - enable or disable FLARM dataport NMEA sentences ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **Sensors** &nbsp; - enable or disable NMEA sentences from (optional) I2C sensors.<br>

### NMEA output

&nbsp;&nbsp;&nbsp;&nbsp; **Off** &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; - do not deliver any of NMEA sentences ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **Serial** &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; - deliver selected NMEA sentences over UART ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **UDP** &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; - deliver selected NMEA sentences over Wi-Fi (UDP dest. port 10110) ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **TCP** &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; - deliver selected NMEA sentences over Wi-Fi (TCP source port 2000) ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **Bluetooth** - deliver selected NMEA sentences over [**built-in**](https://github.com/lyusupov/SoftRF/wiki/Settings#built-in-bluetooth-9) Bluetooth ; <sup>12</sup><br>
&nbsp;&nbsp;&nbsp;&nbsp; **USB** &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; - deliver selected NMEA sentences over built-in USB. <sup>13</sup><br>

<sup>12</sup> - Bluetooth output selection is applicable for SoftRF firmware running on ESP32, ESP32-S3, ESP32-C3, ESP32-C6 and nRF52 platforms only ;<br>
<sup>13</sup> - USB output selection is applicable for SoftRF firmware running on STM32L0, nRF52, SAMD21, LPC4320, RP2040 and ESP32-S3 platforms only.

### GDL90

&nbsp;&nbsp;&nbsp;&nbsp; **Off** &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; - do not deliver Garmin  GDL90 data ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **Serial** &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; - deliver Garmin GDL90 data over UART ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **UDP** &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; - deliver Garmin GDL90 data packets over Wi-Fi (UDP dest. port 4000) ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **Bluetooth** - deliver Garmin  GDL90 data over [**built-in**](https://github.com/lyusupov/SoftRF/wiki/Settings#built-in-bluetooth-9) Bluetooth ; <sup>14</sup><br>
&nbsp;&nbsp;&nbsp;&nbsp; **USB** &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; - deliver Garmin GDL90 data packets over built-in USB. <sup>15</sup><br>

<sup>14</sup> - Bluetooth output selection is applicable for SoftRF firmware running on ESP32, ESP32-S3, ESP32-C3, ESP32-C6 and nRF52 platforms only ;<br>
<sup>15</sup> - USB output selection is applicable for SoftRF firmware running on STM32L0, nRF52, SAMD21, LPC4320, RP2040 and ESP32-S3 platforms only.

### Dump1090

&nbsp;&nbsp;&nbsp;&nbsp; **Off** &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; - do not deliver Dump1090 sentences ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **Serial** &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; - deliver Dump1090 sentences over UART ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **Bluetooth** - deliver Dump1090 sentences over [**built-in**](https://github.com/lyusupov/SoftRF/wiki/Settings#built-in-bluetooth-9) Bluetooth ; <sup>16</sup><br>
&nbsp;&nbsp;&nbsp;&nbsp; **USB** &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; - deliver Dump1090 sentences over built-in USB. <sup>17</sup><br>

<sup>16</sup> - Bluetooth output selection is applicable for SoftRF firmware running on ESP32, ESP32-S3, ESP32-C3, ESP32-C6 and nRF52 platforms only ;<br>
<sup>17</sup> - USB output selection is applicable for SoftRF firmware running on STM32L0, nRF52, SAMD21, LPC4320, RP2040 and ESP32-S3 platforms only.

### Power save

&nbsp;&nbsp;&nbsp;&nbsp; **Disabled** &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; - do not use any of power saving methods ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **WiFi OFF (10 min.)** - turn SoftRF Wi-Fi AP off in 10 minutes after last client has closed it's connection ;<br>
&nbsp;&nbsp;&nbsp;&nbsp; **GNSS** &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; - use GNSS power save method when able ; <sup>18</sup><br>
&nbsp;&nbsp;&nbsp;&nbsp; **No Receive** &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; - disable radio receive feature to reduce device power consumption . <sup>19</sup><br>

<sup>18</sup> - this setting is currently applicable for [**Uni Edition**](https://github.com/lyusupov/SoftRF/wiki/Uni-Edition) only ;<br>
<sup>19</sup> - this setting is applicable for [**Bracelet**](https://github.com/lyusupov/SoftRF/wiki/Bracelet-Edition) and [**Ham**](https://github.com/lyusupov/SoftRF/wiki/Ham-Edition) Editions only.

### Stealth

Enable or disable 'Stealth' mode. Applicable for: **Legacy**, **OGNTP** protocols.

### No track

Enable or disable a tracking permit for ground stations. Applicable for: **Legacy**, **FANET** protocols.

### Radio CF correction <sup>20</sup>

This option is for advanced users only. If you are not certain - make sure that this setting is equal to 0.

Apply a correction of RF carrier frequency. This is a method to compensate deviation of the frequency due to production faults, extreme temperatures and crystal resonator ageing.

Represented in kHz. Range: from -30 up to 30.

Most likely that you don't need to change anything here. [This page](https://github.com/lyusupov/SoftRF/wiki/Frequency-deviation) contains measured frequency deviation of different radio modules been used.

<sup>20</sup> - this setting is applicable for SX1276 radio only.

### IGC key <sup>21</sup>

A 128-bit hexadecimal key that is in use to encrypt an aircraft position information. This feature is designed to ensure secure data transfer through OGN network toward FAI server while FAI/IGC Category 1 sport event is taking place.

Use a key provided by your gliding contest organizer.<br>
Read [**IGC secure flight data trackers**](https://www.fai.org/sites/default/files/6_3_1_bussiness_plan_for_secure_igc_flight_data_trackers_v1.5.pdf) document for more information.

This feature is available since [**Release 1.1**](https://github.com/lyusupov/SoftRF/releases/tag/1.1).<br>
It is applicable for certain hardware platforms only:
* ESP32, ESP32-S3, ESP32-C3 and ESP32-C6
* nRF52840
* CC1352R and CC1312R
* RP2040
* STM32WLE5
* RA4M1

Access to the hexadecimal key on the ESP32-XX is provided through WebUI. For other platforms one should use [NMEA command line method](http://soaringweather.no-ip.info/SoftRF/security.html).

> [!WARNING]
> Use of **wrong key will make your device ignored** by both air traffic and OGN ground stations.<br>
> If you are uncertain - leave the key value to stay 00000000000000000000000000000000 _(i.e. no encryption)_ all the time.

<sup>21</sup> - this setting is applicable for OGNTP radio protocol only ;<br>


<br>

# Defaults

Below is an illustration of default settings for SoftRF firmware [**version 1.0**](https://github.com/lyusupov/SoftRF/releases/tag/1.0)

<br>

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/default_settings.jpg)

<br>

# Backup and restore

To **backup** your settings - take a screenshot of the WebUI or [**SoftRF Tool**](https://github.com/lyusupov/SoftRF/wiki/SoftRF-Configuration-Tool) settings page.<br>
To **restore** your settings - manually set all necessary selectors, buttons and knobs of the WebUI or [**SoftRF Tool**](https://github.com/lyusupov/SoftRF/wiki/SoftRF-Configuration-Tool) settings page while using earlier saved screenshot as a reference.

 