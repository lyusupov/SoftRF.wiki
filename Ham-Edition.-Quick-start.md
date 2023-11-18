1. Make sure that [**TinyUF2** bootloader](https://github.com/adafruit/tinyuf2/releases) **specific to LilyGO T-TWR Plus** is pre-installed on your board.<br>
If it is not - use this illustration to install it by yourself. Put ESP32-S3 into [**Service Mode**](https://github.com/lyusupov/SoftRF/wiki/Ham-Edition#boot-button-function) before flashing.<br>

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/ham-20.jpg)

<br>

A properly installed bootloader is configured to show this picture on the OLED screen:

<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/ham-1.jpg" width="400">

<br>

2. Download firmware binaries into your **Ham Edition**. Follow [these instructions](https://github.com/lyusupov/SoftRF/blob/master/software/firmware/binaries/README.md#esp32-s3).

3. Move your **Ham** into an area of good GPS/GLONASS/BeiDou/Galileo reception, turn on and leave nearby.

4. Connect your Tablet/Cellphone to SoftRF Wi-Fi Access Point.<br> 
**SSID**: SoftRF-XXXXXX<br>
**Key**: 12345678<br>

5. Open up a browser then proceed to this URL: _http://192.168.1.1_ 

6. A page like this should come up:<br>

<!--![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Prime3-20.jpg)-->
![](https://user-images.githubusercontent.com/5849637/251829612-c4c496bd-fa39-463d-82d1-158d142c4be7.png)
<br>

7. Open up **Settings** menu. Select **Region** value to be appropriate for your local area APRS carrier frequency. Press **Save and restart** button.<br>
Use an auxiliary radio to monitor APRS transmit sessions on that frequency.

<br>

<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/ham-21.jpg" width="800">

<br>
<br>

8. Make sure that your **Ham** is located in the vicinity of an APRS repeater or iGate station. [**This map**](https://aprs-map.info/) may help to find one.

<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/ham-6.jpg" width="800">

<br>
<br>

9. Inspect that your **Ham** is shown on an APRS map, like that:

<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/ham-5.jpg" width="800">

<br>
