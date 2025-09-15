![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/skyview-46.jpg)

* [Display notes](https://github.com/lyusupov/SoftRF/wiki/SkyView-Pico#display-notes)
* [Disclaimer](https://github.com/lyusupov/SoftRF/wiki/SkyView-Pico#disclaimer)
* [Bill of materials](https://github.com/lyusupov/SoftRF/wiki/SkyView-Pico#bill-of-materials)
* [Alternative hardware options](https://github.com/lyusupov/SoftRF/wiki/SkyView-Pico#alternative-hardware-options)
    * [Espressif ESP32-S3](https://github.com/lyusupov/SoftRF/wiki/SkyView-Pico#espressif-esp32-s3)
    * [Rockchip RK3506G2](https://github.com/lyusupov/SoftRF/wiki/SkyView-Pico#rockchip-rk3506g2) ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg)
* [Quick start](https://github.com/lyusupov/SoftRF/wiki/SkyView-Pico#quick-start)
* [Firmware](https://github.com/lyusupov/SoftRF/wiki/SkyView-Pico#firmware)
* [Settings](https://github.com/lyusupov/SoftRF/wiki/SkyView-Pico#settings)
* [Buttons](https://github.com/lyusupov/SoftRF/wiki/SkyView-Pico#buttons)
* [USB storage](https://github.com/lyusupov/SoftRF/wiki/SkyView-Pico#usb-storage)
* [Wiring](https://github.com/lyusupov/SoftRF/wiki/SkyView-Pico#wiring)
* [Battery life](https://github.com/lyusupov/SoftRF/wiki/SkyView-Pico#battery-life)
* [Links](https://github.com/lyusupov/SoftRF/wiki/SkyView-Pico#additional-information)

## Purpose

**SkyView Pico** shows traffic information provided by a **FLARM NMEA** or **Garmin GDL90** data source device.<br>

It is best suited to operate as **a companion device** for [**SoftRF**](https://github.com/lyusupov/SoftRF) hardware and it helps to visualize nearby traffic in a user friendly manner.<!-- It was also reported by builders that it operates with **SkyEcho**, **Stratux** and **PilotAware** as well. -->

<br>

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/skyview-48.jpg)

Data input is accepted over:
* Serial interface
* Bluetooth **SPP**
* Bluetooth **LE**
* USB interface

**SkyView Pico** has a lot of similarities with [**SkyView EZ**](https://github.com/lyusupov/SoftRF/wiki/SkyView-EZ).
However, there are **certain limitations of the Raspberry Pico W** hardware:
* spare internal flash memory size is limited to 1 Mbyte - it can store either voice alert files or an aircrafts database file but not both ;
* no NMEA/GDL90 data input over Wi-Fi <sup>1</sup>

<sup>1</sup> - unlike ESP32, the Pico W's Wi-Fi can do either AP or STA mode, but not both at the same time

> [!TIP]
> Internal flash memory filesystem size limit for **Pico 2W** (RP2350) is 3 Mbytes.

The **SkyView Pico** is considered as a "quick build kit" that requires very basic skills from a builder to assemble a complete unit.<br>
 
This **SkyView**'s variant is based on third-party's hardware:
- Waveshare **Pico e-Paper 2.7**

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/skyview-42.jpg)

- and Raspberry Pi Foundation **Pico W**(H).

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/bom/picowh.jpg)

Just plug the **Pico W** product into the pin header of the **Waveshare e-Paper** and you are all set:

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/skyview-47.jpg)

> [!TIP]
> Effective from [Release 0.14](https://github.com/lyusupov/SoftRF/blob/master/software/firmware/binaries/ESP32/SkyView/README.md) of the SkyView firmware - Raspberry **Pico 2W** (RP2350) product  is supported as well:

<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/skyview-57.jpg" width="500">

<br>

## Display notes

**Waveshare Pico e-Paper 2.7** product has two major versions:
* **V1** uses Dalian's GDEW027W3  2.7" inch display
* **V2** uses Dalian's GDEY027T91 2.7" inch display

**ATTENTION**: even though both versions are able to operate with the SkyView firmware _( effective from [Release 0.13](https://github.com/lyusupov/SoftRF/blob/master/software/firmware/binaries/ESP32/SkyView/README.md) )_ , be aware that the new **GDEY027T91 display has issues with UV resistance** capabilities. Be ready to facilitate an **anti-UV** film or glass filter when you are going to use this display outdoor against direct sunlight.

## Disclaimer

In general a lot of Chinese DIY electronics manufacturers are known to behave this way:
- sometimes they may not apply necessary **Q.C.** before releasing of a product from factory ;
- they may arbitrary change schematics and electronic components from one batch to the next one ;
- they may terminate manufacturing of a board just few months after initial production. 
 
Because of that, author of SkyView:
- will reject any hardware related claims associated with Waveshare Pico e-Paper 2.7. Ask for support from seller or manufacturer ;
- reserves the right to suspend or terminate support of Waveshare Pico in the firmware at any time.

For the time being ( May '23 ) there were **no** critical hardware issues reported for current version of the Waveshare Pico board. However things my change over the time...<br>
If you have issues with bringing up your new Waveshare Pico or just not happy with the board - be prepared to execute your Purchase Protection plan.


## Bill of materials

### Required

Number|Part|Qty|Picture|Source
---|---|---|---|--- 
1|Raspberry Pico W(H)|1|![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/bom/picowh.jpg)|[AliExpress 1](https://s.click.aliexpress.com/e/_DD36aMv)&nbsp;[2](https://s.click.aliexpress.com/e/_DcY7StF)&nbsp;[3](https://www.aliexpress.com/item/1005004909874604.html)<br>[Other](https://www.raspberrypi.com/products/raspberry-pi-pico/?variant=raspberry-pi-pico-w)
2|Waveshare Pico e-Paper 2.7&nbsp;<sup>2</sup>|1|![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/bom/wspicoepaper27.jpg)|[AliExpress](https://s.click.aliexpress.com/e/_DDfMOVj)

<sup>2</sup> - **2.7-inch 2-color** (black and white) version of the Waveshare Pico **is the only one supported by SkyView's firmware**.

### Recommended

Number|Part|Qty|Picture|Source
---|---|---|---|--- 
3|Waveshare Pico UPS B|1|![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/bom/pico-ups-b-2.jpg)|[AliExpress](https://s.click.aliexpress.com/e/_Dc64nJx)

## Alternative hardware options

### Espressif ESP32-S3

One may consider to use a Banana Pi **BPI-PicoW-S3** product as a substitute for genuine **Raspberry Pico W** one.<br>

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/bom/BPI-PicoW-S3.jpg)

**Banana PicoW-S3** has the same size and is pin-to-pin compatible with genuine **Raspberry Pico W**.<br>

<br>

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/skyview-56.jpg)

<br>

Unlike the Raspberry product, the Banana one -
* is based on a high performance Espressif **ESP32-S3** SoC ;
* has more spare built-in flash memory space _(approx. 3.5 Mbytes)_ to store both _(voice alerts)_ WAV sample files and aircraft database files at the same time ;
* is able to operate data over Wi-Fi UDP connection just like [**SkyView EZ**](https://github.com/lyusupov/SoftRF/wiki/SkyView-EZ) does. 

<br>

Number|Part|Qty|Picture|Source
---|---|---|---|--- 
4|Banana PI BPI-PicoW-S3|1|![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/bom/BPI-PicoW-S3.jpg)|[AliExpress 1](https://s.click.aliexpress.com/e/_DFRHYMN)&nbsp;[2](https://s.click.aliexpress.com/e/_DBZbzr9)

<br>

### Rockchip RK3506G2

Other option is to use a Luckfox **Lyra B** product as a substitute for genuine **Raspberry Pico W**.<br>

<br>

<img src="https://files.luckfox.com/wiki/img/devkit/Luckfox-Lyra-B/Luckfox-Lyra-B-details-size.jpg" width="600">

<br>
<br>

**Luckfox Lyra B** has the same size and is pin-to-pin compatible with genuine **Raspberry Pico W**.<br>

Unlike the Raspberry product, the Luckfox one -
* is based on a high performance Rockchip **RK3506G2** SoC ;
* has 128 Mbytes of DDR3 RAM ;
* has more of built-in flash memory space _( 256 Mbytes )_ ;
* micro-SD card adapter to store both _( voice alerts )_ WAV sample files and aircraft database files at the same time ;
* is able to operate data over Wi-Fi UDP connection just like [**SkyView EZ**](https://github.com/lyusupov/SoftRF/wiki/SkyView-EZ) does _( with optional Wi-Fi USB adapter )_ . 

<br>

Number|Part|Qty|Picture|Source
---|---|---|---|--- 
5|Luckfox Lyra B|1|![](https://www.luckfox.com/image/cache/catalog/development-board/Luckfox-Lyra/Luckfox-Lyra-1-550x550w.jpg)|[AliExpress](https://aliexpress.com/item/1005008264476560.html)<br>[Luckfox Store](https://www.luckfox.com/Luckfox-Lyra?ci=681)

<br>

## Quick start

Use [these instructions](https://github.com/lyusupov/SoftRF/wiki/SkyView-Pico.-Quick-start) to start operating with your delivered **SkyView Pico** device.

<br>

This is an example of a good looking WebUI status page for **Raspberry Foundation RP2040** target

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/skyview-45.jpg)

<br>

And this one is for recent **Rockchip RK3506** ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg)

<br>

<img src="https://github.com/user-attachments/assets/581b7b44-9cca-47f5-99f4-b305df42912b" />

<br>
<br>

## Firmware

Firmware binaries for the **SkyView Pico** can be downloaded from these locations:
* [Raspberry Pico W](https://github.com/lyusupov/SoftRF/tree/master/software/firmware/binaries/RP2040/SkyView)
* [Raspberry Pico 2W](https://github.com/lyusupov/SoftRF/tree/master/software/firmware/binaries/RP2350/SkyView) ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg)
* [Banana BPI-PicoW-S3](https://github.com/lyusupov/SoftRF/tree/master/software/firmware/binaries/ESP32S3/SkyView)
* Luckfox Lyra B

Please, read [**Release Notes**](https://github.com/lyusupov/SoftRF/blob/master/software/firmware/binaries/ESP32/SkyView/README.md) ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/updated-icon.gif) to keep track of every new update.

## Settings

Description of Web UI settings is located [here](https://github.com/lyusupov/SoftRF/wiki/SkyView-settings).

## Buttons

Buttons assignment depends on the [**Screen rotation**](https://github.com/lyusupov/SoftRF/wiki/SkyView-settings#screen-rotation-4) setting.

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/skyview-44.jpg)


**MODE**<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Short press and release &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; - change view mode or wake up from sleep<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Long press ( >2 sec. ) and release - soft power off (enter into sleep)<br>

**UP**<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; **Radar** view - zoom out<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; **Text** view &nbsp;&nbsp; - previous aircraft info <br>

**DOWN**<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; **Radar** view - zoom in<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; **Text** view &nbsp;&nbsp; - next aircraft info <br>

<br>

## USB storage

Use [these instructions](https://github.com/lyusupov/SoftRF/wiki/SkyView-Pico.-USB-storage) on how to write an appropriate data into **SkyView Pico**'s internal flash memory space by means of a USB connection.

This is an example of a good looking database storage:

<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/skyview-53.jpg" height="452" width="600">

<br>
<br>

## Wiring

### Serial

Both Raspberry and Banana boards are able to operate with 3.3 Volt digital logic levels only.<br>
A builder is responsible to supply an appropriate serial data signal to meet this constraint.

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/skyview-52.jpg)

### Audio

The audio output signal of both Raspberry (PWM) and Banana (PDM) boards varies from 0 to 3.3 Volt.<br>
A builder is responsible to provide an appropriate circuits for:
* DC decoupling
* attenuation
* low-pass filtering
* amplification

prior to delivery of the signal to a loudspeaker.

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/skyview-51.jpg)

### USB Host

This feature is currently applicable for Raspberry Pico W variant only.

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/skyview-55.jpg)

<br>

## Battery life

Approximate current consumption from 3.7 Volt battery:

Board|Raspberry<br>Pico W|Raspberry<br>Pico 2W|Banana<br>BPI-PicoW-S3
---|---|---|--- 
Display|Waveshare Pico<br>e-Paper 2.7 V2|Waveshare Pico<br>e-Paper 2.7 V2|Waveshare Pico<br>e-Paper 2.7 V2
Active<br>Wi-Fi ON<br>BLE ON|<p align="center">70 mA</p>|<p align="center">TBD</p>|<p align="center">120 mA</p>
Active<br>Wi-Fi **OFF**<br>BLE ON|<p align="center">40 mA</p>|<p align="center">TBD</p>|<p align="center">120 mA</p> 
Active<br>Wi-Fi **OFF**<br>BLE **OFF**|<p align="center">30 mA</p>|<p align="center">TBD</p>|<p align="center">60 mA</p> 
Sleep|<p align="center">1.1 mA</p>|<p align="center">TBD</p>|<p align="center">TBD</p> 

Operating time from a full charge depends on your actual battery capacity.

<br>

## Additional information
1. [Raspberry Pico W and 2W](https://www.raspberrypi.com/documentation/microcontrollers/raspberry-pi-pico.html#raspberry-pi-pico-w-and-pico-wh)
2. Waveshare Pico e-Paper 2.7 [**product info**](https://www.waveshare.com/pico-epaper-2.7.htm)
3. Waveshare Pico e-Paper 2.7 [**wiki**](https://www.waveshare.com/wiki/Pico-ePaper-2.7)  and [**schematic**](https://www.waveshare.com/w/upload/0/08/Pico-ePaper-2.7.pdf)
4. Banana PI BPI-PicoW-S3 [**schematic**](https://github.com/BPI-STEAM/BPI-PicoW-Doc/blob/main/sch/BPI-PicoW-V0.4.pdf)
5. [Luckfox Lyra wiki](https://wiki.luckfox.com/Luckfox-Lyra/)
