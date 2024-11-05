* [Benefits](https://github.com/lyusupov/SoftRF/wiki/ESP32%E2%80%90C6-upgrade-for-Standalone-Edition#benefits)
* [Hardware upgrade procedure](https://github.com/lyusupov/SoftRF/wiki/ESP32%E2%80%90C6-upgrade-for-Standalone-Edition#hardware-upgrade-procedure)
* [Disclaimer](https://github.com/lyusupov/SoftRF/wiki/ESP32%E2%80%90C6-upgrade-for-Standalone-Edition#disclaimer)
* [Bill of materials](https://github.com/lyusupov/SoftRF/wiki/ESP32%E2%80%90C6-upgrade-for-Standalone-Edition#bill-of-materials)
* [Software installation procedure](https://github.com/lyusupov/SoftRF/wiki/ESP32%E2%80%90C6-upgrade-for-Standalone-Edition#software-installation-procedure)

This upgrade is possible since the new Wireless-Tag **WT0132C6-S5** _(ESP32-C6)_ module is pin-to-pin compatible with the old Ai-Thinker **ESP-12F** _(ESP8266)_ one.

<br>

![](https://github.com/lyusupov/SoftRF/blob/master/documents/images/bom/WT0132C6-S5.jpg)

<br>

## Benefits

* better GNSS serial input stability
* better Wi-Fi stability
* _(built-in)_ Bluetooth LE data output
* NMEA TCP data output

<br>

## Hardware upgrade procedure

Un-solder **ESP-12F** component from NodeMCU board first, then solder the **WT0132C6-S5** module.

<br>

![](https://github.com/lyusupov/SoftRF/blob/master/documents/images/Standalone-ESP32C6-1.jpg)

## Disclaimer

In general a lot of Chinese DIY electronics manufacturers are known to behave this way:
- sometimes they may not apply necessary **Q.C.** before releasing of a product from factory ;
- they may arbitrary change schematics and electronic components from one batch to the next one ;
- they may terminate manufacturing of a board just few months after initial production. 
 
Because of that, author of **SoftRF**:
- will reject any hardware related claims associated with Wireless-Tag WT0132C6-S5 module. Ask for support from seller or manufacturer ;
- reserves the right to suspend or terminate support of Wireless-Tag WT0132C6-S5 product in the firmware at any time.

For the time being ( Jan '24 ) there were no critical hardware issues reported for current version of the Wireless-Tag WT0132C6-S5. However things my change over the time...<br>
If you have issues with bringing up your new Wireless-Tag WT0132C6-S5 product or just not happy with the module - be prepared to execute your Purchase Protection plan.

<br>

## Bill of materials

Part|Picture|Source
---|---|--- 
Wireless-Tag<br>WT0132C6-S5<br>4 Mbytes|![](https://github.com/lyusupov/SoftRF/blob/master/documents/images/bom/WT0132C6-S5.jpg)|[AliExpress 1](https://s.click.aliexpress.com/e/_DdhysDP)&nbsp;[2](https://s.click.aliexpress.com/e/_DB0ycYV)&nbsp;[3](https://s.click.aliexpress.com/e/_DepD85J)<br>[Alibaba](https://www.alibaba.com/product-detail/original-factory-esp32-c6-soc-wt0132c6-1600988562181.html)

<br>

## Software installation procedure

1. Connect pins **RST** and **EN** together with a jumper 

<br>

![](https://github.com/lyusupov/SoftRF/blob/master/documents/images/Standalone-ESP32C3-2.jpg)

2. Follow [these instructions](https://github.com/lyusupov/SoftRF/blob/master/software/firmware/binaries/README.md#esp32-c6)

3. Remove the jumper then plug the NodeMCU into your [**Standalone Edition**](https://github.com/lyusupov/SoftRF/wiki/Standalone-Edition)

4. Open up the **SoftRF** WebUI status page to inspect if everything is doing good

<br>

![](https://github.com/lyusupov/SoftRF/blob/master/documents/images/Standalone-ESP32C6-2.jpg)

<br>
<br>

## Additional information

1. [Wireless-Tag WT0132C6-S5 product info](https://www.wireless-tag.com/product-item-53.html)
