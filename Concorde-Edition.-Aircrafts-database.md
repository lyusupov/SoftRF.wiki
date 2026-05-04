* [Installation](https://github.com/lyusupov/SoftRF/wiki/Concorde-Edition.-Aircrafts-database#database-installation)
* [Add your device into OGN DDB](https://github.com/lyusupov/SoftRF/wiki/Concorde-Edition.-Aircrafts-database#add-your-device-into-ogn-ddb)

The **Concorde** typically comes with no database been pre-installed.<br>
It is indicated at device boot time by the following message:<br>

<img width="400" src="https://github.com/user-attachments/assets/80bb176c-998c-4605-bd30-233ef644cde5" />

<br>
<br>

## Database installation

<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/bom/microSD.jpg" height="188" width="252">

<br>

Make sure that the card is empty and has been formatted properly.

1. Create **Aircrafts** folder in root directory of your card ;

<img src="https://github.com/lyusupov/SoftRF/raw/master/documents/images/skyview-15.JPG" height="420" width="600">

<br>
<br>

2. Download most recent .CDB file that contains OGN Aircrafts Data from [this location](http://soaringweather.no-ip.info/ADB/data/ogn.cdb) ;

> [!IMPORTANT]  
> Make sure that the file you've downloaded has [valid size](http://soaringweather.no-ip.info/ADB/data/) and MD5 hash ('checksum').

<!-- **ATTENTION**: Effective from October 5th of year 2022 the SoftRF Aircrafts Data file **service is temporarily not available**. -->

3. Copy _ogn.cdb_ file into 'Aircrafts' folder. This is how the disk should look like:<br>

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/Badge-33.jpg)

4. Make safe disconnect of the micro-SD card from the PC. <br> Plug the card into the **Concorde** and power the device on. <br> When the data is loaded properly - it is indicated by the following screen:<br>

<img width="400" src="https://github.com/user-attachments/assets/0ba3e3ac-1885-42d7-9781-39d0a27ee639" />

<br>
<br>

#### Description of data shown on this screen:
1. aircrafts in total
2. registration number of this aircraft
3. make and model
4. competition/tail number 

## Add your device into OGN DDB

1. Visit OGN DDB Wiki page at [this location](http://wiki.glidernet.org/ddb). Register your **Concorde Edition** in the database in accordance with the instructions provided there. Use the **Concorde** Device ID HEX number from the ['Status Screen'](https://github.com/lyusupov/SoftRF/wiki/Concorde-Edition#screen-pages) ;

2. Wait until **3:01** or **15:01** of **UTC time** (whatever is closer). The .CDB file at [this location](http://soaringweather.no-ip.info/ADB/data/ogn.cdb) gets converted from data of official OGN DDB server twice a day automatically ;

3. Download the .CDB file and copy it into 'Aircrafts' folder of the micro-SD card ;

> [!IMPORTANT]  
> Make sure that the file you've downloaded has [valid size](http://soaringweather.no-ip.info/ADB/data/) and MD5 hash ('checksum').

<!-- **ATTENTION**: Effective from October 5th of year 2022 the SoftRF Aircrafts Data file **service is temporarily not available**. -->

4. Shut the **Concorde** down, plug the card into the slot,  then power the device back on. When the data gets loaded - it will identify your device as follows:<br>

<br>

<img width="400" src="https://github.com/user-attachments/assets/ad248012-9c06-4257-9f40-890ca2cecdb2" />

