Below is the bill of materials for the basic Version 1 flow bench build. This is what you will need to procure to replicate the project as shown here in the wiki. Some of these components may be substituted for equivalent parts and the code modified to suit. If you do use alternative components and change the code to work with them, please share your code updates so that others may benefit from your work.

**Please note that whilst the project is still in alpha stage, these materials may change as a result of our testing. Component selection should be fixed by the time we move into beta**

# MAF Sensor

A note on MAF sensors. You will need a datasheet to be able to correctly set up your MAF sensor, or have access to a flow bench where you can map its characteristics. Bosch appear to publish datasheets for its sensors online, so they are a good first choice. Siemens however don't, so you will need to map the sensor on another flow bench or select the same sensor that we used in our flowbench build.

Siemens - 5WK9605

# Arduino

The shield is designed to work on an Arduino Mega 2560. These are readily and cheaply available.

# Pressure sensors

MPXV7007DP

The MPXV7007DP is a -7 to +7kPa sensor. This equates to 28" standard water gauge

https://www.nxp.com/docs/en/data-sheet/MPXV7007.pdf

You can use other sensors but need to consider that using a sensor with a much larger range will reduce the resolution over the typical range you will use. You will also need to use a sensor that has a +/- range as the bench will change from pressure to vacuum when reversing direction for exhaust port testing