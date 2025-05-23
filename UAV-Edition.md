> [!TIP] 
> **UPDATE**<br>
>
> The SoftRF **UAV Edition** device described on this page  was first introduced in **2017**.<br>
> Today, in **2025**, there is a new [**Nano Edition**](https://github.com/lyusupov/SoftRF/wiki/Nano-Edition)&nbsp;![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg) design available. It is way more advanced than the the previous one.

[<img src="https://www.radiomasterrc.com/cdn/shop/files/05_b88ac8e6-7ce5-497f-96a9-2761cd12316f_1800x1800.jpg" width="300">](https://github.com/lyusupov/SoftRF/wiki/Nano-Edition)<br>
Below is a complete description of older SoftRF **UAV Edition** design which is still available on the market.

***

* [Bill of materials](https://github.com/lyusupov/SoftRF/wiki/UAV-BOM)
* [Wiring and pin-out](https://github.com/lyusupov/ESP32-NODEMCU-ADAPTER)
* [Enclosure](https://github.com/lyusupov/SoftRF/tree/master/case/UAV)
* [Hookup](https://github.com/lyusupov/SoftRF/wiki/UAV-Edition#hookup)
* [Settings](https://github.com/lyusupov/SoftRF/wiki/UAV-Edition#settings)
* [Success stories](https://github.com/lyusupov/SoftRF/wiki/UAV-Edition#success-stories)

<br>

## Hookup

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/uav-rx-hookup.jpg)

SoftRF  **UAV Edition** uses a wired connection to autopilot in order to pick current position and time stamp. MAVLINK 1.0 datalink protocol is involved.<br>
It does also supply received air traffic data to an ADS-B capable AP,
such as Pixhawk.<br>

<br>

## Settings

Please, make sure your autopilot is configured in Mission Planner as explained in this page:<br>
[http://ardupilot.org/copter/docs/common-ads-b-receiver.html#setup-through-the-ground-station](http://ardupilot.org/copter/docs/common-ads-b-receiver.html#setup-through-the-ground-station)



You should also switch your SoftRF firmware operation into UAV mode:




![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/firmware-settings-uav.jpg) 


In order to prevent radio interference with other onboard equipment, SoftRF's built-in Wi-Fi transmitter (2.4 Ghz) gets muted all over the time while UAV's AP is in armed state .<br> 

This picture is an illustration for RX capability of the SoftRF-UAV:<br>
(AP's firmware is **ArduCopter 3.4.6** , **Mission Planner**'s version is **1.3.48**)


![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/uav-rx-MP.JPG)

<br>

## Success stories

1. [Ardupilot.org thread](https://discuss.ardupilot.org/t/diy-flarm-ogn-fanet-receiver-for-displaying-gliders-and-motorplanes-in-mission-planner/39341)
