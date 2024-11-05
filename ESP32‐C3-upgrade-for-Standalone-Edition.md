* [Benefits](https://github.com/lyusupov/SoftRF/wiki/ESP32%E2%80%90C3-upgrade-for-Standalone-Edition#benefits)
* [Hardware upgrade procedure](https://github.com/lyusupov/SoftRF/wiki/ESP32%E2%80%90C3-upgrade-for-Standalone-Edition#hardware-upgrade-procedure)
* [Disclaimer](https://github.com/lyusupov/SoftRF/wiki/ESP32%E2%80%90C3-upgrade-for-Standalone-Edition#disclaimer)
* [Bill of materials](https://github.com/lyusupov/SoftRF/wiki/ESP32%E2%80%90C3-upgrade-for-Standalone-Edition#bill-of-materials)
* [Software installation procedure](https://github.com/lyusupov/SoftRF/wiki/ESP32%E2%80%90C3-upgrade-for-Standalone-Edition#software-installation-procedure)

This upgrade is possible since the new Ai-Thinker **ESP-C3-12F** _(ESP32-C3)_ module is pin-to-pin compatible with the old Ai-Thinker **ESP-12F** _(ESP8266)_ one.

<br>

![](https://github.com/lyusupov/SoftRF/blob/master/documents/images/bom/esp-c3-12f.jpg)

<br>

## Benefits

* better GNSS serial input stability
* better Wi-Fi stability
* _(built-in)_ Bluetooth LE data output
* NMEA TCP data output

<br>

## Hardware upgrade procedure

Un-solder **ESP-12F** component from NodeMCU board first, then solder the **ESP-C3-12F** module.

<br>

![](https://github.com/lyusupov/SoftRF/blob/master/documents/images/Standalone-ESP32C3-1.jpg)

## Disclaimer

In general a lot of Chinese DIY electronics manufacturers are known to behave this way:
- sometimes they may not apply necessary **Q.C.** before releasing of a product from factory ;
- they may arbitrary change schematics and electronic components from one batch to the next one ;
- they may terminate manufacturing of a board just few months after initial production. 
 
Because of that, author of **SoftRF**:
- will reject any hardware related claims associated with Ai-Thinker ESP-C3-12F module. Ask for support from seller or manufacturer ;
- reserves the right to suspend or terminate support of Ai-Thinker ESP-C3-12F product in the firmware at any time.

For the time being ( Feb '23 ) there were no critical hardware issues reported for current version of the Ai-Thinker ESP-C3-12F. However things my change over the time...<br>
If you have issues with bringing up your new Ai-Thinker ESP-C3-12F product or just not happy with the module - be prepared to execute your Purchase Protection plan.

<br>

## Bill of materials

Part|Picture|Source
---|---|--- 
Ai-Thinker<br>ESP-C3-12F<br>4 Mbytes|![](https://github.com/lyusupov/SoftRF/blob/master/documents/images/bom/esp-c3-12f.jpg)|[AliExpress 1](https://s.click.aliexpress.com/e/_DC5S2EH)

<br>

## Software installation procedure

1. Connect pins **RST** and **EN** together with a jumper 

<br>

![](https://github.com/lyusupov/SoftRF/blob/master/documents/images/Standalone-ESP32C3-2.jpg)

2. Follow [these instructions](https://github.com/lyusupov/SoftRF/blob/master/software/firmware/binaries/README.md#esp32-c3)

3. Remove the jumper then plug the NodeMCU into your [**Standalone Edition**](https://github.com/lyusupov/SoftRF/wiki/Standalone-Edition)

4. Open up the **SoftRF** WebUI status page to inspect if everything is doing good

<br>

![](https://github.com/lyusupov/SoftRF/blob/master/documents/images/Standalone-ESP32C3-4.jpg)
