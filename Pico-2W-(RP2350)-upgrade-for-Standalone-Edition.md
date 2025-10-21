Use of a Raspberry Pico 2W together with SoftRF **Standalone Edition** is possible by means of an adapter board.

<br>

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Standalone-RP2350-3.jpg)

<br>

## Benefits

These are some benefits for use of Pico 2W (RP2350) as a component of SoftRF **Standalone Edition** over NodeMCU (ESP8266):

* better GNSS serial input stability
* better Wi-Fi stability
* _(built-in)_ Bluetooth LE or "Classic" SPP data output
* NMEA TCP data output

Even though primary target for this adapter is Raspberry Pico 2W (RP2350), it is known to work nicely with
* Raspberry Pico W (RP2040)
* [**Banana PicoW**](https://wiki.banana-pi.org/BPI-PicoW-S3) (ESP32-S3)
* [**Luckfox Lyra**](https://github.com/lyusupov/SoftRF/wiki/Luckfox-Lyra-(RK3506)-upgrade-for-Standalone-Edition) (RK3506, Linux)

and may _(or may not)_ work in the future with other devices implemented in Pico form factor, such as
* Milk-V Duo (SG2002, Linux)
* Luckfox Pico (RV1103, Linux)

<br>

## Bill of materials

Number|Part|Qty|Picture|Source
---|---|---|---|---
1|Raspberry Pico 2W(H)&nbsp;<sup>1</sup>|1|![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/bom/picowh.jpg)|[AliExpress](https://www.aliexpress.com/item/1005007661772006.html)<br>[Other](https://www.raspberrypi.com/products/raspberry-pi-pico-2/?variant=pico-2-w)
2|1x40 female header 2.54mm|1|![](https://github.com/lyusupov/SoftRF/blob/master/documents/images/bom/f1x40.jpg)|Local
3|Bosch BMP280<br>pressure<br>sensor|1|![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/bom/bmp-280.jpg)|[AliExpress](http://s.click.aliexpress.com/e/Ole590MC)<br>

> [!IMPORTANT]
> <sup>1</sup> - be aware that regular Pico 2 has no built-in wireless features available which makes it less useful for the purpose of SoftRF project.<br>
> Please, make sure that you are ordering right Pico **2W** (**W**ireless) model.

<br>

## Wiring

> [!TIP]
> For the purpose of this document it was most time efficient to make the adapter with use of a prototype board.<br>
> We will be happy to see a volunteer who will design a PCB for the adapter then share it's Gerber files to public.
> PCB needs few days to wait _(manufacturing)_ but takes less time **and skills** to solder.

<br>

NodeMCU|Pico|BMx280 sensor|Function
--|--|--|--
D0|2||RADIO BUSY
D1|13||LED ring
D2|15||RADIO RESET
D3|1||GNSS RxD
D4|20|SDA|
&nbsp;|21|SCL|
&nbsp;|3V3(OUT)|VCC|
&nbsp;|GND|GND|
3V3|3V3(OUT)||
GND|GND||
D5|10||RADIO SCK
D6|12||RADIO MISO
D7|11||RADIO MOSI
D8|3||RADIO SLAVE SELECT
RxD|5||UART RxD
TxD|4||UART TxD
GND|GND||
3V3|3V3(OUT)||
SD3|9||buzzer
SD2|0||GNSS TxD (optional)

<br>

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Standalone-RP2350-4.jpg)

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Standalone-RP2350-2.jpg)

<br>

> [!TIP]
> The Raspberry Pico 2W [pinout was chosen to be compatible](https://github.com/lyusupov/SoftRF/wiki/Lego-Edition#alternative-hardware-option) with:
> * [WaveShare Pico-LoRa-SX1262-868M](https://www.waveshare.com/wiki/Pico-LoRa-SX1262-868M) sub-1GHz ISM band radio daughter board ;<br>
> * [WaveShare Pico-GPS-L76B](https://www.waveshare.com/wiki/Pico-GPS-L76B) GNSS daughter board ;<br>
> * [WaveShare Pico Environment Sensor](https://www.waveshare.com/wiki/Pico-Environment-Sensor) module.<br>
>
> This means that the same **SoftRF firmware binary** that is targeted for the Pico 2W with the adapter to Standalone Edition may (or may not) be used with the WaveShare products as well.

## Assembly

This adapter has a nice fit to the Standalone Edition board.

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Standalone-RP2350-1.jpg)

<br>

## Software installation procedure

1. Follow [these instructions](https://github.com/lyusupov/SoftRF/blob/master/software/firmware/binaries/README.md#first-time-firmware-installation-procedure)
2. Open up the **SoftRF** WebUI status page to inspect if everything is doing good

![](https://github.com/user-attachments/assets/75f48f5f-10ef-4faf-a8df-c2eab675feca)
