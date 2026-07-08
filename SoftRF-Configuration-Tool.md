
<p><img src="https://github.com/lyusupov/SoftRF/blob/master/documents/images/SoftRF_Tool-7.jpg" width="800" height="592"></p>

* [Disclaimer](https://github.com/lyusupov/SoftRF/wiki/SoftRF-Configuration-Tool#disclaimer)
* [Requirements](https://github.com/lyusupov/SoftRF/wiki/SoftRF-Configuration-Tool#requirements)
* [Installation](https://github.com/lyusupov/SoftRF/wiki/SoftRF-Configuration-Tool#installation)
* [Usage](https://github.com/lyusupov/SoftRF/wiki/SoftRF-Configuration-Tool#usage)
* [Known issues](https://github.com/lyusupov/SoftRF/wiki/SoftRF-Configuration-Tool#known-issues) ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg)


**SoftRF Tool** is a cross-platform (Android and iOS) application that is designed to manage device settings of those SoftRF Editions that do not have built-in Wi-Fi and WebUI, such as:
1) [Badge](https://github.com/lyusupov/SoftRF/wiki/Badge-Edition) ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg)
2) [Card](https://github.com/lyusupov/SoftRF/wiki/Card-Edition) ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg)
3) [Handheld](https://github.com/lyusupov/SoftRF/wiki/Handheld-Edition) ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg)
4) [ES](https://github.com/lyusupov/SoftRF/wiki/ES-Edition)
5) [Lego](https://github.com/lyusupov/SoftRF/wiki/Lego-Edition)
6) [Balkan](https://github.com/lyusupov/SoftRF/wiki/Balkan-Edition)
7) [Academy](https://github.com/lyusupov/SoftRF/wiki/Academy-Edition)
8) [Uni](https://github.com/lyusupov/SoftRF/wiki/Uni-Edition)
9) [Dongle](https://github.com/lyusupov/SoftRF/wiki/Dongle-Edition) ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg)
10) [Mini](https://github.com/lyusupov/SoftRF/wiki/Mini-Edition)
11) [Cozy](https://github.com/lyusupov/SoftRF/wiki/Cozy-Edition) ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg)

This application has been solely developed by an independent author [Dmitry Dudkin](https://github.com/dmitrydudkin) as a part of this [Feature Request](https://github.com/lyusupov/SoftRF/issues/101).<br>

<!-- <p><img src="https://github.com/lyusupov/SoftRF/blob/master/documents/images/SoftRF_Tool-2.jpg" width="300" height="514">
<img src="https://github.com/lyusupov/SoftRF/blob/master/documents/images/SoftRF_Tool-6.jpg" width="300" height="515"></p> -->

## Disclaimer

**SoftRF Tool** is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  

If this app works for you - nice, if it doesn't - we basically don't care.

## Requirements

* [SoftRF firmware 1.0-**RC9**](https://github.com/lyusupov/SoftRF/releases) or higher
* Android 5.0 or higher <sup>1</sup>
* Bluetooth 4.0 or higher
* USB Host

<sup>1</sup> - this tool is not available for iOS yet<br>

## Installation

<!--
 1. Download **APK** package file of the application from [this location](https://disk.yandex.ru/d/2F24l3rZFxuPAw?ncrnd=8672) ;

2. Open up the downloaded file. This should trigger an installation procedure to start up ;

It is recommended to do not allow for the app to access any of private data sources, except Bluetooth:

<img src="https://github.com/lyusupov/SoftRF/blob/master/documents/images/SoftRF_Tool-1.jpg" width="400" height="682">
-->

Install [the application](https://play.google.com/store/apps/details?id=com.dda.softrftool) from Google Play Store. You can use the QR code above to get quick access to the app.

An alternative way to reach the app is to download APK file from any of [public resources](https://www.google.com/search?q=SoftRF+Tool+apk). Open the downloaded APK file up. This should trigger a start of it's installation procedure.

A copy of the APK file is [shared over **Google Drive**](https://drive.google.com/file/d/1udNOCTPzG0553NeroncG5srnUD-p-kxr/view?usp=sharing) as well.

## Usage

1. Turn your SoftRF device on and wait until full completion of it's boot sequence ;

2. Open the **SoftRF Tool** up

![](https://github.com/lyusupov/SoftRF/blob/master/documents/images/SoftRF_Tool-2.jpg)

<br>

3. Select your device connection method, such as: Bluetooth LE (BLE) or USB.<br>
   When BLE is selected, the app will start to look for any available Bluetooth LE device in the vicinity.<br>
   Tap on your SoftRF device name to connect.

<br>

![](https://github.com/lyusupov/SoftRF/blob/master/documents/images/SoftRF_Tool-3.jpg)

<br>

4. Edit your device settings. Read [this page](https://github.com/lyusupov/SoftRF/wiki/Settings) for description of every option available.<br>
   Don't forget to touch '**Save**' icon before you leave the app.<br>
   _(You need to alter at least one setting for the '**Save**' icon to appear)_

<br>

![](https://github.com/lyusupov/SoftRF/blob/master/documents/images/SoftRF_Tool-4.jpg)

<br>

5. Confirm the action by touching '**Save and Restart**':

<br>

![](https://github.com/lyusupov/SoftRF/blob/master/documents/images/SoftRF_Tool-5.jpg)

## Known issues

1. The tool has an issue with setting of a specific aircraft type that has numeric Id greater than (decimal) 9, such as:
    * Balloon
    * UAV
    * Static

    An attempt to set any of these types causes **the tool to no longer enter into basic settings menu**.<br>
    Apply [**SoftRF online Basic tool**](http://soaringweather.no-ip.info/SoftRF/basic.html) together with USB or [**Web Bluetooth LE Terminal**](https://loginov-rocks.github.io/Web-Bluetooth-Terminal/) to select an aircraft type other than listed above, then resume use of the **SoftRF Tool** app.<br>
One can try out [**SoftRF Configurator**](https://github.com/egzumer/softrf_configurator) ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg) application as an alternative.

2. Selection of these aircraft types
    * Jet
    * Parachute

    is not available with the **SoftRF Tool** app. If you need them - use
    * [**SoftRF online Basic tool**](http://soaringweather.no-ip.info/SoftRF/basic.html), or
    * [**SoftRF Configurator**](https://github.com/egzumer/softrf_configurator) ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg)

3. Selection of these radio protocols
    * ADS-L
    * 1090ES (ADS-B @ 1090 MHz)
    * UAT (ADS-B @ 978 MHz)
    * PRoL (APRS via LoRa)

    is not available with the **SoftRF Tool** app. If you need them - use
    * [**SoftRF online Basic tool**](http://soaringweather.no-ip.info/SoftRF/basic.html) , or
    * [**SoftRF Configurator**](https://github.com/egzumer/softrf_configurator) ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg)

4. The **SoftRF Tool** version 1.2 is currently out of sync with [SoftRF settings API](https://github.com/lyusupov/SoftRF/blob/master/software/app/interface/SoftRF.h). It makes an unwanted reset of aircraft database selector into "OFF" state while in use with SoftRF **Badge** firmware version 1.5 or higher.<br><!--See [this issue report](https://github.com/lyusupov/SoftRF/issues/175#issuecomment-2463867037) for details.<br>-->Use [**SoftRF online UI tool**](http://soaringweather.no-ip.info/SoftRF/ui.html) together with [**Web Bluetooth LE Terminal**](https://loginov-rocks.github.io/Web-Bluetooth-Terminal/) to select a proper aircraft database setting.<br>
One can try out [**SoftRF Configurator**](https://github.com/egzumer/softrf_configurator) ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg) application as an alternative.

5. The tool may fail to read/write settings from/to a device connected by USB cable.<br> Try to disconnect and reconnect again - this typically does the trick.

6. The tool may fail to show RMC sentences in the NMEA monitor screen.
