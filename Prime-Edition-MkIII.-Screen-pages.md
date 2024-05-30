* [Radio](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkIII.-Screen-pages#radio)
* [Status](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkIII.-Screen-pages#status)
* [Text](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkIII.-Screen-pages#text)
* [Baro](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkIII.-Screen-pages#baro)
* [G load](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkIII.-Screen-pages#g-load)

Regardless of the screen page being selected, the **Prime Edition Mark III** does execute the same background tasks all the time.<br>
It means that, when your primary traffic display is the XCSoar or LK8000 app running on a mobile device connected to the **Prime Mark III** by Wi-Fi or Bluetooth LE - it is safe to switch the **Mark III** into 'Status', 'Baro' or 'G load' screen mode and you will not loose anything this case.

## Radio

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Prime3-5.jpg)

**ID** &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; - unique device ID of this **Prime Mark III** unit<br>
**PROTOCOL** - current radio protocol in use<br>
**RX** &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; - radio packets received<br>
**TX** &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; - radio packets transmitted<br>

## Status

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Prime3-6.jpg)

**ACFTS** &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; - a number of aircrafts 'in sight'<br>
**SATS** &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; - a number of satellites in use<br>
**FIX** &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; - indicates if the device has a positive GNSS fix<br>
**UPTIME** &nbsp;&nbsp;&nbsp;&nbsp; - time since power on or reset<br>
**BAT** &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; - battery voltage<br>

## Text

In this example, a traffic object _(the first one out of two)_ is at `7 o'clock` _(relative to the current GNSS ground track)_, `0.8 km` out and `262 meters` below of the SoftRF carrier aircraft. The air traffic type is `Glider`:

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Prime3-2.jpg)

One may see this picture when there is no any traffic around:

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Prime3-22.jpg)

All the display units on this screen are metric unless the 'US/CA' [Region setting](https://github.com/lyusupov/SoftRF/wiki/Settings#region-6) is selected. In the latter case all the display units are imperial ones.

## Baro

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Prime3-7.jpg)

> [!NOTE]  
> 'Baro' page is not available when the air pressure sensor is missing.

> [!WARNING]  
> Reported values may deviate from true values at any time.

## G load

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Prime3-8.jpg)

> [!NOTE]  
> 'G load' page is not available when the IMU sensor is missing.

> [!WARNING]  
> **Uncalibrated** reading is displayed - it may deviate from true 'G load' value at any time.
