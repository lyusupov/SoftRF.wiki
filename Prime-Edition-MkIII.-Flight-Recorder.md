> [!IMPORTANT]  
> _The **Flight Recorder** is NOT certified by IGC GFAC as an "approved" flight data logger_.<br>
> _And there is no any intention to apply for the certification procedure either soon or in the future_.


This feature is designed to give a simple and affordable way to record a flight:
- straight into **IGC** <sup>1</sup> data **format**, and 
- direct onto an **SD card** storage. 

<sup>1</sup> - few **A** , **B** , **G** , **H** and **I** record types are the only supported out of full [IGC FR technical specifications](https://xp-soaring.github.io/igc_file_format/igc_fr_specification_with_al8_2023-2-1_0.pdf).

> [!IMPORTANT]
> [**Air pressure sensor**](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkIII#air-pressure-option) _(built-in or a one connected to I<sup>2</sup>C bus pins header)_ is required for this function.

<br>

Below is an illustration of how the recorded file is shown in most commonly used [**SeeYou**](https://www.naviter.com/products/seeyou/) ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg) flight analysis software:
<br>

<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/iLogger-SeeYou.JPG">

<br>
<br>

> [!TIP]
> One should format a micro-SD card prior to first use with the SoftRF **Flight Recorder** feature.<br>
> Use the [**official SD formatter**](https://www.sdcard.org/downloads/formatter/). Other tools like built-in PC, Mac, Linux ones may or may not work.

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/bom/microSD.jpg)

<br>

> [!WARNING]
> Hot-plug of the micro-SD card is not supported at this time!<br>
> Always [turn the **Prime Mark III** device OFF](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkIII#power-pwr-button-function) prior to insertion or ejection of the card.

<br>

The **FlightRecorder.ini** file contains certain settings for the IGC logger feature.<br>
If this file does not exist on the micro-SD card yet - the **Prime Mark III** device will try to create **FlightRecorder.ini** file with default settings in there.<br>
Use a text editor on a Windows/Linux/MacOS computer to alter the logger settings prior to it's first actual use.

<br>

<img src="https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Prime3-32.jpg" width="800">

<br>
<br>
<br>

One can download IGC files from micro-SD card of the **Prime 3** device by using it's WebUI as well.

<br>

<img src="https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Prime3-28.jpg" width="800">

<br>
<br>

## SD card service life

The **Flight Recorder** feature writes IGC B and G-records on the SD card every 2-5 seconds _(the log interval specified in **FlightRecorder.ini** file)_.<br>
In order to guarantee compliance with the IGC competition 120 seconds maximum gap rule - every write session uses a zero buffering principle to make sure that no records will be lost if the device experiences an unexpected reset action.<br>
This approach applies substantial wear on the SD card internal flash memory structure.

> [!WARNING]
> To maintain reliable operation of the SD card as the IGC log data storage, please:
> 1) do not delete old IGC files from the card - let a new file to occupy never used space ;
> 2) replace the card with a new one every 100-200 of the logged (flight) hours.
