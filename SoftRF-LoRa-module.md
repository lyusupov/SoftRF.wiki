* [Pros](https://github.com/lyusupov/SoftRF/wiki/SoftRF-LoRa-module#pros)
* [Schematics](https://github.com/lyusupov/SoftRF/wiki/SoftRF-LoRa-module#schematics)
* [PCB](https://github.com/lyusupov/SoftRF/wiki/SoftRF-LoRa-module#pcb-manufacturing)
* [BOM](https://github.com/lyusupov/SoftRF/wiki/SoftRF-LoRa-module#bill-of-materials)
* [Errata](https://github.com/lyusupov/SoftRF/wiki/SoftRF-LoRa-module#errata)
* [Upgrade with **Semtech SX1262** radio](https://github.com/lyusupov/SoftRF/wiki/SoftRF-LoRa-module#upgrade-with-semtech-sx1262-radio)
* [Upgrade with **Semtech LR1121** radio](https://github.com/lyusupov/SoftRF/wiki/SoftRF-LoRa-module#upgrade-with-semtech-lr1121-radio) ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg)
* [Upgrade with most recent **Semtech LR2021** radio](https://github.com/lyusupov/SoftRF/wiki/SoftRF-LoRa-module#upgrade-with-most-recent-semtech-lr2021-radio) ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg)

<br>

This module is designed to be pin-to-pin compatible with Nordic NRF905-based one.<br>
Physical dimensions are very close.

<!-- ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/rfm95w-nrf905-small.jpg) -->
![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/rfm95w-nrf905-1_2-small.jpg)

# Pros:
* better link budget ;
* very flexible RF chip settings allow implementation for variety of radio protocols, such as (FSK modulated):
    * "Legacy" (FLARM AIR V7) ;
    * [P3I](https://github.com/lyusupov/SoftRF/wiki/PilotAware-compatibility) (PilotAware) ;
    * [OGNTP](https://github.com/lyusupov/SoftRF/wiki/OGNTP-compatibility) (OGN tracker)
* when Semtech's proprietary **LoRa** modulation is in use, operating range of the SoftRF is increasing up to 2-4 times **under same Tx power level**.<br>
One known good implementation of the **LoRa** modulation for aviation proximity awareness is:
    * [FANET](https://github.com/lyusupov/SoftRF/wiki/FANET-compatibility) protocol (Skytraxx)

# Schematics

![](https://github.com/lyusupov/SoftRF/blob/master/hardware/SoftRF-LoRa-schematics-rev1.2.png)

If you would like to print the schematics I would suggest to use [this PDF file](https://github.com/lyusupov/SoftRF/blob/master/hardware/SoftRF-LoRa-schematics-rev1.2.pdf). 

# PCB manufacturing

You can order the PCB direct from manufacturer: <sup>1</sup>

&nbsp;&nbsp;&nbsp;&nbsp; <!-- <a href="https://oshpark.com/shared_projects/NxDuMzwo"><img src="https://oshpark.com/assets/badge-5b7ec47045b78aef6eb9d83b3bac6b1920de805e9a0c227658eac6e19a045b9c.png" alt="Order from OSH Park"></img></a> --> <a href="https://PCBs.io/share/rYeN0"><img src="https://s3.amazonaws.com/pcbs.io/share.png" alt="Order from PCBs.io"></img></a><br>

It should typically cost you around 3 USD for minimum 4 pcs of PCB with basic international shipping included in.

Expect to wait:
- 1 week for panelization
- 2 weeks for fabrication 
- 1-2 weeks for delivery to your location

Alternatively you may pick [these Gerber files](https://github.com/lyusupov/SoftRF/raw/master/hardware/SoftRF-LoRa-PCB-Gerber-rev1.2.zip) and order the PCB from a local manufacturer of your preference.

<sup>1</sup> - SSL Cert error warning may come up - it is known to be safely ignored

# Bill of materials

Number|Part|Qty|Picture|Source
---|---|---|---|---
1|PCB|1|![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/SoftRF-LoRa-PCB-1.2.JPG)|<!-- <a href="https://oshpark.com/shared_projects/NxDuMzwo"><img src="https://oshpark.com/assets/badge-5b7ec47045b78aef6eb9d83b3bac6b1920de805e9a0c227658eac6e19a045b9c.png" alt="Order from OSH Park"></img></a> --><a href="https://PCBs.io/share/rYeN0"><img src="https://s3.amazonaws.com/pcbs.io/share.png" alt="Order from PCBs.io"></img></a>
2|HopeRF RFM95-868|1|![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/bom/rfm95-868.jpg)|[AliExpress](https://www.aliexpress.com/item/RFM95-RFM95W-868-915-RFM95-868MHz-RFM95-915MHz-LORA-SX1276-wireless-transceiver-module-Best-quality/32832739318.html)
3|Female SMA-KHD|1|![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/bom/sma-khd.jpg)|[AliExpress](https://www.aliexpress.com/item/10-Pcs-SMA-Female-Jack-Solder-Edge-1-6mm-Space-PCB-Mount-Straight-RF-Connector-New/32842094243.html) <!-- (https://www.aliexpress.com/item/Free-Shipping-10pcs-SMA-KE-Jack-Female-Connector-To-Edge-Mount-PCB-Board-Receptacle-Adaptor/1432181391.html) -->
4|2x7 male header 2.54mm|1|![](https://github.com/lyusupov/SoftRF/blob/master/documents/images/bom/pld14.jpg)|Local
5|Capacitor 10uF|1|![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/bom/decoupler.jpg)|Local
6|1x40 male header 2.54mm|1|![](https://github.com/lyusupov/SoftRF/blob/master/documents/images/bom/m40.jpg)|[AliExpress](https://www.aliexpress.com/item/10pcs-40-Pin-1x40-Single-Row-Male-2-54-Breakable-Pin-Header-Connector-Strip-for-Arduino/32806313091.html)

# Errata

## Revision 1.2

No known errors.

## Revision 1.1

[This module revision](https://oshpark.com/shared_projects/NxDuMzwo) has no connection between RFM95W's RESET pad and MCU.<br>
<br>
Although there were no any issues detected in operation with current SoftRF firmware, in theory this may
cause unwanted behaviour when SoftRF user switches RF protocol from any FSK-based (Legacy, PAW, OGN) onto LoRa-based (FANET) or backward.<br>
<br>
Full "power off" - "power on" cycle of the unit should help as a workaround.<br>

### Fix

Solder a wire as shown on this picture:<br>
<br>

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/rfm95w-nrf905-1_1-errata.jpg)

<br>
<br>

# Upgrade with **Semtech SX1262** radio

One has a chance to build the **SoftRF LoRa** board with **Semtech SX1262** radio 

<br>

<img src="https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images//SoftRF-LoRa-upgrade-3.jpg" width="800">

<br>
<br>

The upgrade is possible by soldering an **HPDTeK HPD16A** module

> [!TIP]
> The module has been delivered from [**LilyGO Store**](https://lilygo.cc/products/t-deck-accessories) ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg)

![](https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images//SoftRF-LoRa-upgrade-4.jpg)

This module is mostly pin compatible with HopeRF RFM95-868 one listed in the BoM above.<br>

<br>

# Upgrade with **Semtech LR1121** radio

One has a chance to build the **SoftRF LoRa** board with **Semtech LR1121** radio ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg)

<br>

<img src="https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images//SoftRF-LoRa-upgrade-1.jpg" width="800">

<br>
<br>

The upgrade is possible by soldering a **LilyGO T-LR1121** module _( also known as [**HPDTeK HPD-16E**](https://www.hpdtek.cn/productinfo/3501934.html) )_

> [!TIP]
> The modules pictured below have been delivered from [**LilyGO Store**](https://lilygo.cc/) ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg)

<br>

<img src="https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/Prime3-35.jpg" width="800">

<br>
<br>

Datasheet: [**HPD16E V1.1**](https://github.com/Xinyuan-LilyGO/T-Display-S3-Pro-MVSRLora/blob/main/information/HPD16E_Series_V0.1_20230913.pdf) ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg)

The module is mostly pin compatible with HopeRF RFM95-868 one listed in the BoM above.<br>
However, applying of two external wires is necessary.

Pin|header
---|---
&nbsp;|&nbsp;
&nbsp;|&nbsp;
&nbsp;|&nbsp;
&nbsp;|&nbsp;
&nbsp;|&nbsp;
&nbsp;|DIO11
BUSY|&nbsp;

<br>

<img src="https://raw.githubusercontent.com/lyusupov/SoftRF/master/documents/images/SoftRF-LoRa-upgrade-2.jpg" width="800">

<br>
<br>

The radio has been initialized by SoftRF firmware and is able to transmit and receive.

<br>

<img src="https://github.com/user-attachments/assets/fc54bc73-da32-44bf-ba12-e59e94752525" />

<br>
<br>
<br>
<br>

# Upgrade with most recent **Semtech LR2021** radio

One has a chance to build the **SoftRF LoRa** board with **Semtech LR2021** radio ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg)

For the moment I've ran out of spare **SoftRF LoRa** PCBs.<br>
I didn't want to wait for a new batch and decided to speed up development by using a prototype board at this time.

<br>

<img src="https://github.com/user-attachments/assets/eb574eab-f9fe-4293-9dca-e702337986f7" width="500">

<br>
<br>

The upgrade is possible by soldering this new **LilyGO T-LR2021** ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/new-icon.jpg) module

> [!TIP]
> The module pictured below has been delivered from [**LilyGO Store**](https://lilygo.cc/) ![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/hot_icon.jpg)

<br>

<img src="https://github.com/user-attachments/assets/638819bd-cfa0-420f-a393-723e0921a9f0" width="800">

<br>
<br>

The radio has been initialized by SoftRF firmware and is able to transmit and receive.<br>
These protocols are known to work good with the LR2021 module:
* OGNTP
* Legacy (AIR V7)
* FANET
* P3I (PilotAware)
* EASA ADS-L

<br>

<img src="https://github.com/user-attachments/assets/5b8dedbe-df73-4d14-aaab-8fda42f401c1" />

<br>
<br>
<br>
<br>

## ADS-B

It was also validated that **the LR2021 radio can receive ADS-B @ 1090 MHz**.

<br>

<img width="721" src="https://github.com/user-attachments/assets/b9808cc4-7520-4d61-a379-d2aeada57a8f" />

<br>
<br>

<img width="539" src="https://github.com/user-attachments/assets/f5d6a723-af60-46a3-bb2d-3220516e1744" />

<br>
<br>

![Image](https://github.com/user-attachments/assets/61b2a63b-ff61-4e03-9cdd-c0544f11603d)





