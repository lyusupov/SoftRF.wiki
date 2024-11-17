There are two types of the expansion module available.<br>
The first one is a bare-bone pin-to-pin cable. The second one is populated with MPU-9250 IMU sensor and MSM261 MEMS microphone.

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Badge-44.jpg)

The module occupies a miniature slot on the T-Echo main board.

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Badge-45.jpg)

Just plug it in like that and you are all set.

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Badge-46.jpg)

Certain pads of the cable have direct match to pinout of most I2C sensors on the market. One can use it to connect a BMP280 air pressure sensor (if your T-Echo variant does not have it built-in) 

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Badge-47.jpg)

Either MPU-9250 or _more recent_ ICM-20948 IMU sensor can be purchased separately.<br>
This is a picture of LilyGO ICM-20948 sensor board applicable for the **Expansion module**.

<br>

<img src="https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/bom/ticm-1.jpg" width="600">

<br>
<br>

When a sensor is connected properly - it gets detected at boot time. 

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Badge-49.jpg)

<br>

> [!NOTE]
> Basic (MPU-9250) IMU support is a part of [**Release 1.2** firmware](https://github.com/lyusupov/SoftRF/releases/tag/1.2) update.<br>
> ICM-20948 sensor is supported since SoftRF firmware [**Release 1.6**](https://github.com/lyusupov/SoftRF/releases/tag/1.6)

<br>

The data from air pressure and/or IMU sensors gets displayed on the [Baro](https://github.com/lyusupov/SoftRF/wiki/Badge-Edition.-Screen-pages#baro) and [G load](https://github.com/lyusupov/SoftRF/wiki/Badge-Edition.-Screen-pages#g-load) UI pages respectively.

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Badge-16.jpg)

<br>

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Badge-52.jpg)

<br>

There is an option to connect an external RS-232C device to UART pins of the **T-Echo** MCU.

Function|Pin
---|---
**Tx**D|P0.06
**Rx**D|P0.08


![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Badge-50.jpg)

<br>

**Signal levels**: 3.3 Volt<br>
**Transfer settings**: 38400 bps, 8N1<br>

<br>

Use the [**SoftRF Configuration Tool**](https://github.com/lyusupov/SoftRF/wiki/SoftRF-Configuration-Tool) then to alter direction of data output.

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Badge-51.jpg)

<br>

## Bill of materials

Number|Part|Qty|Picture|Source
---|---|---|---|--- 
1|LilyGO&#174;<br>T-Echo&nbsp; Expansion module|1|![](https://github.com/lyusupov/SoftRF/blob/master/documents/images/bom/gpio_module.jpg)|[AliExpress](https://s.click.aliexpress.com/e/_AXinRH)
2|Bosch BMP280<br>pressure<br>sensor|1|![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/bom/bmp-280.jpg)|[AliExpress](http://s.click.aliexpress.com/e/Ole590MC)<br>
3|LilyGO&#174;<br>ICM-20948<br>IMU sensor|1|![](https://cdn.shopify.com/s/files/1/0617/7190/7253/files/LILYGO-T-ICM-20948_3.jpg)|[AliExpress](https://s.click.aliexpress.com/e/_DCYxwEh)