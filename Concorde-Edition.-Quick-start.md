1. Download ESP32-P4 firmware binary into your **Concorde Edition**. Follow [**these instructions**](https://github.com/lyusupov/SoftRF/blob/master/software/firmware/binaries/README.md#esp32-p4) ;

2. Install ESP32-C6 firmware binary into Wi-Fi/Bluetooth co-processor of the **Concorde**
   * take the ESP32-C6 firmware binary from [**this location**](https://github.com/Xinyuan-LilyGO/T-Display-P4/tree/v1/firmware/%5BT-Display-P4%5D%5Besp32c6_slave_esp_hosted_mcu_network_adapter%5D)<!--(https://github.com/Xinyuan-LilyGO/T-Display-P4/tree/main/firmware/%5BT-Display-P4%5D%5Besp32c6_slave_esp_hosted_mcu_network_adapter%5D)--> ;
   * use wires and USB adapter specified in the [**Recommended List**](https://github.com/lyusupov/SoftRF/wiki/Concorde-Edition#recommended) ;
   * connect the adapter to the **Concorde Edition** as explained there: https://github.com/Xinyuan-LilyGO/T-Display-P4/issues/14 <br>

        <img width="400" src="https://github.com/user-attachments/assets/f736bf85-a5a7-4898-a733-70c6fa5ba26b" /><br>


   * use the same online **Web flasher** tool as in `step 1` to program the Wi-Fi/Bluetooth co-processor component. 

> [!TIP]
> In case of troubles, please, read [**Flashing the Coprocessor Network-Adapter Firmware**](https://github.com/Xinyuan-LilyGO/T-Display-P4#flashing-the-coprocessor-network-adapter-firmware) instructions from LilyGO manufacturer.

3. Move your **Concorde** into an area of good GPS/GLONASS/BeiDou/Galileo reception, turn on and leave nearby.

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

12. Push **Monitor** button and see if your tablet/phone is receiving NMEA data from your **Concorde Edition**:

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
