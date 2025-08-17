Use of a **Luckfox Lyra** together with SoftRF **Standalone Edition** is possible by means of an adapter board.

<br>

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Lyra-3.jpg)

<br>

## Specifications

Component|Data
---|---
Processor(s) | 3 x 32-bit Cortex A7 @ 1.2 GHz<br> 1 x 32-bit Cortex-M0
Memory | 128MB DDR3
MIPI Interface|Supports MIPI interface (2-lane, 22-pin)<br>with a maximum output resolution of 1280x800@60fps
USB|2 x USB OTG 2.0
GPIO|24 RM_IO pins
Int. storage|256MB of SPI NAND FLASH
Ext. storage|TF Card
Operating System|Buildroot or Ubuntu 22.04

<br>

## Bill of materials

Number|Part|Qty|Picture|Source
---|---|---|---|---
1|Luckfox Lyra B|1|![](https://www.luckfox.com/image/cache/catalog/development-board/Luckfox-Lyra/Luckfox-Lyra-1-550x550w.jpg)|[AliExpress](https://aliexpress.com/item/1005008264476560.html)<br>[Luckfox Store](https://www.luckfox.com/Luckfox-Lyra?ci=681)
2|1x40 female header 2.54mm|1|![](https://github.com/lyusupov/SoftRF/blob/master/documents/images/bom/f1x40.jpg)|Local
3|Bosch BMP280<br>pressure<br>sensor|1|![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/bom/bmp-280.jpg)|[AliExpress](http://s.click.aliexpress.com/e/Ole590MC)<br>

<br>

## Wiring

> [!TIP]
> For the purpose of this document it was most time efficient to make the adapter with use of a prototype board.<br>
> We will be happy to see a volunteer who will design a PCB for the adapter then share it's Gerber files to public.
> PCB needs few days to wait _(manufacturing)_ but takes less time **and skills** to solder.

<br>

NodeMCU|Lyra|BMx280 sensor|Function
--|--|--|--
D0|RMIO 12||RADIO BUSY
D1|RMIO 4||LED ring
D2|RMIO 2||RADIO RESET
D3|RMIO 1||GNSS RxD
D4|RMIO 27|SDA|
&nbsp;|RMIO 26|SCL|
&nbsp;|3V3(OUT)|VCC|
&nbsp;|GND|GND|
3V3|3V3(OUT)||
GND|GND||
D5|RMIO 7||RADIO SCK
D6|RMIO 5||RADIO MISO
D7|RMIO 6||RADIO MOSI
D8|RMIO 13||RADIO SLAVE SELECT
RxD|RMIO 23||UART RxD
TxD|RMIO 22||UART TxD
GND|GND||
3V3|3V3(OUT)||
SD3|RMIO 8||buzzer
SD2|RMIO 0||GNSS TxD (optional)

<br>

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Standalone-RP2350-4.jpg)

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Lyra-4.jpg)

<br>

> [!TIP]
> The Luckfox Lyra [pinout was chosen to be compatible](https://github.com/lyusupov/SoftRF/wiki/Lego-Edition#alternative-hardware-option) with:
> * [WaveShare Pico-LoRa-SX1262-868M](https://www.waveshare.com/wiki/Pico-LoRa-SX1262-868M) sub-1GHz ISM band radio daughter board ;<br>
> * [WaveShare Pico-GPS-L76B](https://www.waveshare.com/wiki/Pico-GPS-L76B) GNSS daughter board ;<br>
> * [WaveShare Pico Environment Sensor](https://www.waveshare.com/wiki/Pico-Environment-Sensor) module.<br>
>
> This means that the same **SoftRF firmware binary** that is targeted for the Luckfox Lyra with the adapter to Standalone Edition may (or may not) be used with the WaveShare products as well.

## Assembly

This adapter has a nice fit to the Standalone Edition board.

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Lyra-2.jpg)

<br>

## Software installation procedure

1. Follow [these instructions](https://github.com/lyusupov/SoftRF/blob/master/software/firmware/binaries/README.md#first-time-firmware-installation-procedure)
2. Open up the **SoftRF** WebUI status page to inspect if everything is doing good

<br>

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Lyra-1.jpg)
