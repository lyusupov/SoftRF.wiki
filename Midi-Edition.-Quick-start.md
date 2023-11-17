1. Make sure that [**TinyUF2** bootloader](https://github.com/adafruit/tinyuf2/releases) **specific to Heltec Wireless Tracker** is pre-installed on your board.<br>
If it is not - use this illustration to install it by yourself. Put ESP32-S3 into [**Service Mode**](https://github.com/lyusupov/SoftRF/wiki/Midi-Edition#boot-button-function) before flashing.<br>

![](https://user-images.githubusercontent.com/5849637/283881231-057e7f5b-8926-48ab-8cad-7a5750d9e6fe.jpg)

<br>

A properly installed bootloader is configured to flicker with this white LED :

<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/midi-2.jpg" width="400">

<br>

2. Download firmware binaries into your **Midi Edition**. Follow [these instructions](https://github.com/lyusupov/SoftRF/blob/master/software/firmware/binaries/README.md#esp32-s3).

3. Move your **Midi** into an area of good GPS/GLONASS/BeiDou/Galileo reception, turn on and leave nearby.

4. Connect your Tablet/Cellphone to SoftRF Wi-Fi Access Point.<br> 
**SSID**: SoftRF-XXXXXX<br>
**Key**: 12345678<br>

5. Open up a browser then proceed to this URL: _http://192.168.1.1_ 

6. A page like this should come up:<br>

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Prime3-20.jpg)

<br>

7. Open up **Settings** menu. Select **NMEA** **UDP** option. Press **Save and restart** button.

<br>
<br>

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/PE2_QS_p2.jpg)

<br>
<br>

8. Disconnect from SoftRF AP and connect to internet.<br>
Install [XCSoar app](https://play.google.com/store/apps/details?id=org.xcsoar) from Google Play.<br>
Re-connect to SoftRF AP.<br>


9. Open the **XCSoar** app in **Fly** mode. Double tap the screen then select **Config**:

<br>
<br>


![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/PE2_QS_p3.jpg)

<br>
<br>

10. Select **Devices**:

<br>
<br>


![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/PE2_QS_p4.jpg)

<br>
<br>

11. Push **Edit** button then configure the device as follows:

<br>
<br>


![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/PE2_QS_p9.jpg)

<br>
<br>


![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/PE2_QS_p5.jpg)

<br>
<br>

12. Push **Monitor** button and see if your tablet/phone is receiving NMEA data from your **Midi Edition**:

<br>
<br>

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/PE2_QS_p6.jpg)

<br>
<br>


13. Return all the way back to **XCSoar** main screen:

<br>
<br>

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/PE2_QS_p7.jpg)

<br>
<br>


14. Swipe three times to the left to reach **Radar View**. When any other traffic <sup>(**SoftRF** or **OGN Tracker**)</sup> is around - you should see it on this screen:


<br>
<br>

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/PE2_QS_p8.jpg)

<br>
<br>
