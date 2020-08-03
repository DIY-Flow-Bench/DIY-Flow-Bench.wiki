## Getting the right components

Selection of the components you use to build your bench is the most important aspect of ensuring that your build goes smoothly, or in some cases even works at all. Not all MAF sensors are made equal and not all MAF sensors have published flow characteristic data that you can use to set up your MAF sensor within the code.

For ease of creation we recommend using one of the default sensors as the data for these are already included in the code. The GM LS2 sensor is a good choice as it has a maximum flow value of 277cfm and validated flow data.

If for some reason you cannot use the standard sensors, or just want to use something different, then you will find the following information useful.


## Selecting a MAF sensor

The important information you need to consider when selecting a MAF sensor is what output type does it have and what does this output mean in real terms. Most MAF sensors provide a 0-5v output signal, which integrates nicely into an Arduino infrastructure as that also uses 5v, but we need to know what any given voltage actually represents in terms of flow.

Fortunately some manufacturers publish datasheets that include technical information on the output characteristics of their sensors. Generally this is in the form of a graph that shows voltage on one axis and flow (usually in mg/sec, kg/min or kg/hour) on the other. From this you will be able to create a table that plots Voltage against CFM. This is an easy conversion to carry out, more information on how to do this can be found in the 'Customisation' section.

You may also find data published online that lists MAF voltage to flow values. There are some links on the Reference Information page that may be of help.

Some MAF sensors however do not give a volts to flow type of output. They may provide an output that is frequency related or is in strokes versus time, where strokes describes the rise and fall of the piston. Whilst these types of MAF sensors may be able to be integrated, there will be some additional work to be able to do this that falls outside of what is supported here. 

There are also some sensors that do not have a volts > datavalue relationship in their datasheets, but instead use 1024 datapoints thus providing a 10bit datastructure that can be directly used by the Arduino.

So it is a good idea to research your MAF sensor before procuring it, as just getting any random sensor from the local wreckers yard may not yield you with a usable sensor. Make sure you have access to the sensor data before buying it, or even better use the projects default recommendation.

It should also be noted that calculating MAF mapping from OBD2 data is not accurate. The intake systems in cars are very restrictive and highly influence the results, such that unless you use the entire intake system in your bench, the MAF will read completely differently from the published / measured data.


## Selecting pressure sensors.

You can use a wide range of pressure sensors. There are many different types available that will work. For example there are lots of sensors packaged up for use in Arduino projects on breakout boards that can be used. 

One consideration however is the range of the sensor (its Full Scale Deflection or FSD). If the range of the sensor is an order of magnitude larger than the range you need to measure, then the sensor will have a poor resolution as it is only reading across a very small portion of its overall range and this will directly impact the quality and accuracy of the results.

We have selected MPXV7007DP pressure sensors as they have a range of +/- 28"/wg which is about the range of a professional flow bench.  It should also be noted that the sensor we have chosen will read both positive and negative values. This is important as the bench will change from vacuum to pressure when testing exhaust port flow. You can still use a regular sensor that only has a positive range, however you will need to swap the tubing over when you change bench direction.

The +/- range is also very useful for pitot probes as you can then use the bench reference pressure, which will then display results as high pressure and low pressure areas.


## Selecting Temperature / Humidity / Barometric Sensors

To calculate accurate flow figures the current temperature, humidity and barometric pressure needs to be considered. The BME280 sensor combines all three readings into one sensor. These are readily and cheaply available. We recommend the Sparkfun 10-pin BME280 breakout board as it makes the sensor easy to connect, plus we've tested it and it works. (NOTE: we tested a generic version)

NOTE: whilst the BMP280 is from the same family of sensors, it only measures temperature and barometric pressure. Support for the BMP will be dropped by RC1.


## Display / Input Method Support

The default display used by the code is the DfRobot 1602 LCD Keypad Shield. This simply plugs directly onto the Arduino board. This display will work out-of-the-box and integrates on-board push buttons which are used for menu control. 

Other displays and input methods can be used as long as they are supported by the tcMenu library. For example:

- I2C based Liquid Crystal displays
- Adafruit GFX displays
- U8G2 based displays
- Rotary encoder / click wheels
- Discrete push-buttons or other direct input methods

NOTE: Whilst tcMenu supports full graphic displays, they will require additional functions and methods not yet written to drive the graphics. So at this stage we recommend using either the default screen or a multi line character based LCD derivative such as a 2002 or a 2004.

The planned Arduino shield which plugs directly onto the Arduino board may interfere with the DfRobot 1602 LCD Keypad Shield. At this stage it is unknown whether the DfRobot 1602 LCD Keypad Shield will be compatible with V2 hardware for this reason.


## Advanced API communications

From V1 Beta Release #9 an API interface is available via the serial communications interface. This allows access to all menu functions via Serial communications. For example; the Arduino serial monitor. All menu commands are available to the API. Additionally there are various diagnostic commands available to the API that are not available to the regular LCD menus.

The system can easily be used without an LCD display unit attached, instead using the serial monitor to send and receive commands

For a full listing of all API commands, please refer to the API section