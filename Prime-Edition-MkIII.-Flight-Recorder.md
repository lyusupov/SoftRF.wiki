**ATTENTION !**

---

_This **Flight Recorder** is NOT certified by IGC GFAC as an "approved" flight data logger_.<br>
_And there is no any intention to apply for the certification procedure either soon or in the future_.

---

This feature is designed to give a simple and affordable way to record a flight:
- straight into **IGC** <sup>1</sup> data **format**, and 
- direct onto an **SD card** storage. 

<sup>1</sup> - few **A** , **B** , **G** , **H** and **I** record types are the only supported out of full [IGC FR technical specifications](https://xp-soaring.github.io/igc_file_format/igc_fr_specification_with_al8_2023-2-1_0.pdf).

Below is an illustration of how the recorded file is shown in most commonly used [**SeeYou**](https://www.naviter.com/products/seeyou/) flight analysis software:
<br>

<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/iLogger-SeeYou.JPG">

<br>
<br>

**ATTENTION !**<br>
One should format a micro-SD card prior to first use with the SoftRF **Flight Recorder** feature.<br>
Use the [**official SD formatter**](https://www.sdcard.org/downloads/formatter/). Other tools like built-in PC, Mac, Linux ones may or may not work.

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/bom/microSD.jpg)

<br>

[Air pressure sensor](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkIII#air-pressure-option) _(built-in or a one connected to I<sup>2</sup>C bus pins header)_ is required for this function.

<br>

The **FlightRecorder.ini** file contains descriptors of IGC logger features. It the file does not exist on the micro-SD card - the **Prime Mark III** device will try to create a default one.<br>
Use a text editor on a Windows/Linux/MacOS computer to alter the logger settings before it's first actual use.

<br>

<img src="https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Prime3-32.jpg" width="800">

<br>
<br>
<br>

Read _(download)_ access to the IGC files is possible with **Prime 3** WebUI as well.

<br>

<img src="https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Prime3-28.jpg" width="800">




