Below is the bill of materials for the basic Version 1 flow bench build. This is what you will need to procure to replicate the project as shown here in the wiki. Some of these components may be substituted for equivalent parts and the code modified to suit. If you do use alternative components and change the code to work with them, please share your code updates so that others may benefit from your work.

## MAF Sensor

A note on MAF sensors. You will need a datasheet to be able to correctly set up your MAF sensor, or have access to a flow bench where you can map its characteristics. Bosch appear to publish datasheets for its sensors online, so they are a good choice. Siemens however doesn't, so you will need to map the sensor using another flow bench or select a sensor that we already have data for. 

MAFs sensors are integrated into the code using lookup tables. Each sensor has its own unique data file which can be found in the /mafData/ folder of the distribution. You will find an example file there that you can use to create your own from as well as a few sensors that we have either found data for or have mapped ourselves. Check the comments at the top of the data file to see whether the data has been validated.

There's a number of online resources that list MAF sensor characteristics, some of these are listed in the reference information section.

A good choice of sensor based on maximum flow is the sensor used with LS2 engines (AC Delco Part No. 92281162). This has a maximum flow of approximately 277cfm, which should be sufficient for most benches. This is also a sensor that we have OEM Data for. The datafile can be found in the mafData folder.


## ~~Arduino~~

~~The shield is designed to work on an Arduino Mega 2560. These are readily and cheaply available.~~

~~You can easily port the code to work on other Arduino platforms by creating a pin-out map in the boards.h file.~~

~~NOTE: shield design has been pushed out until the V2 release.~~

## ESP32

The processor type has been upgraded to use the ESP32. At present the development version is using the ESPduino but this may change prior to the official release as it is I/O limited.

You can easily port the code to work on other Arduino platforms by creating a pin-out map in the boards.h file.

NOTE: shield design has been pushed out until the V2 release.


## Pressure sensors

MPXV7007DP

The MPXV7007DP is a -7 to +7kPa sensor. This equates to 28" standard water gauge

https://www.nxp.com/docs/en/data-sheet/MPXV7007.pdf

You can use other sensors but need to consider that using a sensor with a much larger range will reduce the resolution over the typical range you will use. You will also need to use a sensor that has a +/- range as the bench will change from vacuum to pressure when reversing direction for exhaust port testing or for use with a Pitot tube

## Temperature / Humidity / Baro

BME280 

The BM_**E**_280 is a combined Temp / Humidity / Baro sensor.

NOTE: The more readily available BM_**P**_280 does not measure humidity


~~## Display~~

~~It is not necessary to connect a display to be able to use the system You can easily monitor and control the system via the Arduino serial monitor. You can do this by using the commands listed in the API section of the WIKI.~~

~~Should you want to connect a display and use the system without needing to use the serial monitor, you can use any of the display & controller combinations supported by the TCMenu project.~~

NOTE: the ESP32 port does not use or require a display unit as the GUI is provided by a web interface that can be accessed via a browser on a computer or tablet. It is also possible to access via a mobile.