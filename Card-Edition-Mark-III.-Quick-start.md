<!--
> [!IMPORTANT]  
> For the time being, users of **Card Edition Mark III** should [**build the SoftRF firmware binary**](https://github.com/lyusupov/SoftRF/tree/master/software/firmware/source#nrf52840) by themselves.<br>
> <br>
-->

<!--
> [!TIP]  
> One can try a **Beta** version of the Card Mk.III firmware binary [**from this location**](https://github.com/user-attachments/files/30921174/SoftRF_TEcho_Card_14.zip).
-->


* [Installation](https://github.com/lyusupov/SoftRF/wiki/Card-Edition.-Quick-start#installation)
* [Bluetooth LE](https://github.com/lyusupov/SoftRF/wiki/Card-Edition.-Quick-start#bluetooth-le)
* [Restore Meshtastic](https://github.com/lyusupov/SoftRF/wiki/Card-Edition.-Quick-start#restore-meshtastic)

## Installation

1. Try to enter DFU mode manually: press and hold the device button, then **quickly** connect the charging cable twice, the white LED will be solid, and a virtual disk with **X1** volume name should appear in your "File manager" afterwards ;

<img width="852" height="640" alt="DFUEnterManually (3)" src="https://github.com/user-attachments/assets/313bd57c-f431-4dce-aa35-3fb5a7dfe8e7" />


<!--![](https://files.seeedstudio.com/wiki/SenseCAP/MeshTrackerX1/DFUEnterManually.gif)
<img src="https://files.seeedstudio.com/wiki/SenseCAP/MeshTrackerX1/DFUEnterManually.gif" />-->
<!--&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;In case of troubles with use of the animated picture - watch [**this video on YouTube**](https://www.youtube.com/watch?v=eFL0ff76Os4) on how to enter<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;the Device Firmware Upgrade (DFU) mode.-->

2. Download a release of Meshtastic firmware for nRF52840 ( file name **firmware-nrf52840-X.X.X.XXXXXXX.zip** ) from [this location](https://github.com/meshtastic/firmware/releases) then extract **Meshtastic_nRF52_factory_erase_v3_S140_7.3.0.uf2** from the ZIP ;

3. Drag the **Meshtastic_nRF52_factory_erase_v3_S140_7.3.0.uf2** file by your pointing device (mouse, trackball,...) , then drop it into **X1** disk. Wait until the file transfer is complete ;

<!--<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/Card-2.jpg" width="800">-->
<img width="800" src="https://github.com/user-attachments/assets/b86eea31-fcf9-42b8-b445-860d2e892b28" />

<br>
<br>

> [!TIP]
> If the **X1** disk does not come up after the Meshtastic nRF52 factory erase - reconnect the USB cable twice while holding the button pressed, as explained at the Step 1

> [!IMPORTANT]  
> This step is required to remove some data left from Meshtastic in the MeshTracker X1 device flash memory . SoftRF Bluetooth LE feature may fail to operate properly if this step is not done

4. Download **mesh_tracker_x1_bootloader-0.11.0_s140_6.1.1.zip** file from [**this location**](https://github.com/lyusupov/Adafruit_nRF52_Bootloader/releases/tag/0.11.0) ;

<img width="800" src="https://github.com/user-attachments/assets/25fb1f55-bda6-4233-9904-0ca9a50632c6" />

<br>

5. Download **adafruit-nrfutil** file from [**this location**](https://github.com/adafruit/Adafruit_nRF52_nrfutil/releases) and extract the ZIP ;

6. Update the bootloader. 

* Users of **Microsoft Windows** can take this picture as a reference:

<!--<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/Card-3.jpg" width="800">-->
<img width="800" src="https://github.com/user-attachments/assets/5896a151-92f4-474f-93d3-616bd3e1f223" />

<br>
<br>

* Users of **Apple macOS** may consider to [**watch this video** from Seeed Studio](https://files.seeedstudio.com/wiki/SenseCAP/Meshtastic/flash%20bootloader.mp4).<br>
    Use it together with the bootloader binary file been downloaded at Step 4.

<img src="https://files.seeedstudio.com/wiki/SenseCAP/Meshtastic/flash-success.png" width="800" />

<br>

> [!IMPORTANT]  
> This step is required because Meshtastic for MeshTracker X1 uses **SoftDevice 7.3.0** while SoftRF uses **SoftDevice 6.1.1** across all the nRF52 devices being supported

7. Inspect that the update gives positive effect necessary:

<!--<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/Card-4.jpg" width="800">-->
<img width="800" src="https://github.com/user-attachments/assets/07fe6d25-b46c-411f-ac93-36ddc46682d7" />

<br>
<br>

8. Follow [regular instructions](https://github.com/lyusupov/SoftRF/tree/master/software/firmware/binaries#nrf52840) to install SoftRF firmware binary into your **Card Edition Mk.III** ;

<!--<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/Card-5.jpg" width="800">-->
<img width="800" src="https://github.com/user-attachments/assets/d262998d-14e0-44eb-8ba4-967ce2cce218" />

<br>
<br>

9. Turn on power of your SoftRF unit by the button press and release. Wait until 4 tones beep ;

<br>

10. Move your **Card Mk.III** into an area of good GPS/GLONASS reception and wait few minutes until it will pick satellites up. The device will start to transmit as soon as it gets a GNSS fix. A pick of very first GNSS fix is accompanied by playing a short melody ;

<br>

11. Use [**SoftRF Tool**](https://github.com/lyusupov/SoftRF/wiki/SoftRF-Configuration-Tool)&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg) to connect with the **Card Mk.III**:

<!--<img width="538" height="661" src="https://github.com/user-attachments/assets/29e4649c-bb39-4244-a5b4-2ba049466fab" />-->
<img width="538" height="661" src="https://github.com/user-attachments/assets/9304bdec-0022-41ab-b758-71facd057ba8" />

<br>
<br>

## Bluetooth LE

1. Install [XCSoar app](https://play.google.com/store/apps/details?id=org.xcsoar) from Google Play.<br>

2. Open the **XCSoar** app in **Fly** mode. Double tap the screen then select **Config**:

<br>
<br>

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/PE2_QS_p3.jpg)

<br>
<br>

3 Select **Devices**:

<br>
<br>

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/PE2_QS_p4.jpg)

<br>
<br>

4. Push **Edit** button then configure the device as follows:

<br>
<br>

![Full picture](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Badge-10.jpg)|![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Badge-11.jpg)
:---:|:---:

<br>
<br>

5. Use **Monitor** button to inspect appropriate NMEA data flow

<br>
<br>

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Badge-12.jpg)

<br>
<br>

6. Return all the way back to **XCSoar** main screen:

<br>
<br>

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/PE2_QS_p7.jpg)

<br>
<br>

7. Swipe three times to the left to reach **Radar View**. When any other traffic <sup>(another **SoftRF** unit or **Skytraxx**)</sup> is around - you should see it on this screen:

<br>
<br>

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Badge-13.jpg)

<br>

> [!IMPORTANT]  
> Default radio [protocol setting](https://github.com/lyusupov/SoftRF/wiki/Card-Edition#default-settings) for the **Card Edition Mark III** is **FANET**.<br>However, most of other SoftRF devices use **OGNTP** protocol as the default one.<br>Devices can "see" each other when they operate on the same radio protocol only !

<br>


## Restore Meshtastic

Follow [these instructions](https://wiki.seeedstudio.com/x1_get_started_for_meshtastic/#bootloader-installation) on the Seeed Studio wiki to bring Meshtastic firmware back.<br>
Install the bootloader first, then install the Meshtastic.
