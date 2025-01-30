* [Installation](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkIII.-Aircrafts-database#database-installation)
* [Add your device into OGN DDB](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkIII.-Aircrafts-database#add-your-device-into-ogn-ddb)

The **Prime Mk3** typically comes with no database been pre-installed.<br>
It is indicated at device boot time by the following message:<br>

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/Prime3-15.jpg)

<br>

## Database installation

1. Power on the **Prime Mk3** and wait until completion of the boot sequence. Connect the device to a PC with USB cable ;

2. A pop-up message may come up to indicate that some disk needs to apply a certain format procedure. Confirm to format this 2.6 Mbytes storage with default FAT filesystem settings. Recommended volume name is **DATA** ;

3. Create 'Aircrafts' folder on the disk ;

4. Download most recent .CDB file that contains OGN Aircrafts Data from [this location](http://soaringweather.no-ip.info/ADB/data/ogn.cdb) ;

> [!IMPORTANT]  
> Make sure that the file you've downloaded has [valid size](http://soaringweather.no-ip.info/ADB/data/) and MD5 hash ('checksum').

<!-- **ATTENTION**: Effective from October 5th of year 2022 the SoftRF Aircrafts Data file **service is temporarily not available**. -->

5. Copy _ogn.cdb_ file into 'Aircrafts' folder. This is how the disk should look like:<br>

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/Badge-33.jpg)

6. Make safe disconnect of the **Prime Mk3** disk from the PC. Then apply power off & power on cycle. When the data is loaded properly - it is indicated by the following screen:<br>

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/Prime3-16.jpg)

#### Description of data shown on this screen:
1. aircrafts in total
2. registration number of this aircraft
3. make and model
4. competition/tail number 

## Add your device into OGN DDB

1. Visit OGN DDB Wiki page at [this location](http://wiki.glidernet.org/ddb). Register your **Prime Edition Mark III** in the database in accordance with the instructions provided there. Use the **Prime Mk3** Device ID HEX number from the ['Radio Screen'](https://github.com/lyusupov/SoftRF/wiki/Prime-Edition-MkIII.-Screen-pages#radio) ;

2. Wait until **3:01** or **15:01** of **UTC time** (whatever is closer). The .CDB file at [this location](http://soaringweather.no-ip.info/ADB/data/ogn.cdb) gets converted from data of official OGN DDB server twice a day automatically ;

3. Download the .CDB file and copy it into 'Aircrafts' folder of your **Prime Mk3** internal storage ;

> [!IMPORTANT]  
> Make sure that the file you've downloaded has [valid size](http://soaringweather.no-ip.info/ADB/data/) and MD5 hash ('checksum').

<!-- **ATTENTION**: Effective from October 5th of year 2022 the SoftRF Aircrafts Data file **service is temporarily not available**. -->

4. Shut the **Prime Mk3** down, then restart. When the data gets loaded - it will identify your device as follows:<br>

<br>

![](https://github.com/lyusupov/SoftRF/raw/master/documents/images/Prime3-17.jpg)
