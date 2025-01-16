## Getting the right components

If you want to build your own shield, selection of the components you use to build your bench is the most important aspect of ensuring that your build goes smoothly, or in some cases even works at all. Not all MAF sensors are made equal and not all MAF sensors have published flow characteristic data that you can use to set up your MAF sensor within the code.

For ease of creation we recommend using one of the default sensors as the data for these are already included in the code. The AUSI RS4 sensor (BOSCH_0280218067) is a good choice as it has a maximum flow value of over 800cfm and validated flow data.

If for some reason you cannot use the standard sensors, or just want to use something different, then you will find the following information useful.


## Selecting a MAF sensor

![PXL_20230115_222738272 MP](https://user-images.githubusercontent.com/3038710/220845050-2156ae21-d9bc-49be-b8da-b4e2ebd7b4c5.jpg)


The most important information you need to consider when selecting a MAF sensor is what output type does it have and what does this output mean in real terms. Most MAF sensors provide a 0-5v output signal, which integrates nicely into an MCU infrastructure as that also uses 5v, but we need to know what any given voltage actually represents in terms of flow.

Fortunately some manufacturers publish data-sheets that include technical information on the output characteristics of their sensors. Generally this is in the form of a graph that shows voltage on one axis and flow (usually in mg/sec, kg/min or kg/hour) on the other. From this you will be able to create a table that plots Voltage against CFM. This is an easy conversion to carry out, more information on how to do this can be found in the 'Customisation' section.

You may also find data published online that lists MAF voltage to flow values. There are some links on the Reference Information page that may be of help.

Some MAF sensors however do not give a volts to flow type of output. They may provide an output that is frequency related or is in strokes versus time, where strokes describes the rise and fall of the waveform. Whilst these types of MAF sensors are planned to be integrated for the V3 release, they will not work with the current V2 code. You can however use a frequency to voltage converter to translate the frequency output into 0-5v signal. This will allow you to connect the MAF as per a regular voltage based MAF. However you will need to generate a relationship table that plots Voltage against Flow.

There are also some sensors that do not have a volts > data-value relationship in their datasheets, but instead use 1024 datapoints thus providing a 10bit data-structure that can be directly used by the Arduino. This type of output also relates to the output voltage range of the sensor, so as long as you know the minimum and maximum voltage output, you can translate the data-values into voltage-values.

So it is a good idea to research your MAF sensor before procuring it, as just getting any random sensor from the local wreckers yard may not yield you with a usable sensor. Make sure you have access to the sensor data before buying it, or even better use the projects default recommendation.

It should also be noted that calculating MAF mapping from OBD2 data is not accurate. The intake systems in cars are very restrictive and highly influence the results, such that unless you use the entire intake system in your bench, the MAF will read completely differently from the published / measured data.

MAF selection should also be relative to what you plan to test. There is no point in choosing the Bosch 0280218067 MAF with a max flow of 884cfm, if the largest thing you will flow test only flows 15-20cfm. This would mean that you are only using 5% of the overall range of the MAF, which reduces accuracy as the resolution of the system is massively reduced.

So when choosing your MAF, consider the max flow rate that you may need to measure and then size the system accordingly, 

The following table outlines the MAF data files included in the DIYFB project.

| MAF      | Part No.   | Application  | Max Flow | Diameter | Type    | Validated |
|----------|------------|--------------|----------|----------|---------|-----------|
| AC Delco | [92281162](https://github.com/DeeEmm/DIY-Flow-Bench/blob/master/ESP32/DIY-Flow-Bench/mafData/ACDELCO_92281162.cpp)   | LS2          | 283cfm   | 94mm     | Voltage | No       |
| AC Delco | [19330122](https://github.com/DeeEmm/DIY-Flow-Bench/blob/master/ESP32/DIY-Flow-Bench/mafData/ACDELCO_19330122.cpp)   | Z06          |          | 85mm     | Voltage | No        |
| Bosch    | [0280218067](https://github.com/DeeEmm/DIY-Flow-Bench/blob/master/ESP32/DIY-Flow-Bench/mafData/BOSCH_0280218067.cpp) | Audi RS4     | 884cfm   | 82mm     | Voltage | Yes       |
| Delphi   | [AF10058](https://github.com/DeeEmm/DIY-Flow-Bench/blob/master/ESP32/DIY-Flow-Bench/mafData/DELPHI_AF10058.cpp)    | LS2          | 283cfm   | 94mm     | Voltage | No       |
| Delphi   | [AF10118](https://github.com/DeeEmm/DIY-Flow-Bench/blob/master/ESP32/DIY-Flow-Bench/mafData/DELPHI_AF10118.cpp)   | 5.0 Explorer |          | 70mm     | Voltage | No        |
| Siemens  | [5WK9605](https://github.com/DeeEmm/DIY-Flow-Bench/blob/master/ESP32/DIY-Flow-Bench/mafData/SIEMENS_5WK9605.cpp)    | BMW M54B30   |          | 72mm     | Voltage | No        |
| VDO      | [AFM-043](https://github.com/DeeEmm/DIY-Flow-Bench/blob/master/ESP32/DIY-Flow-Bench/mafData/VDO_AFM_043.cpp)    | LS1          |          | 74mm     | Voltage | No        |

_NOTE: Sensors previously validated under pre RC9 versions of the codebase need to be converted and revalidated for use with firmware from version RC9 onwards. We will update the table above as each sensor is validated._

It is also possible to increase or decrease the effective range of a published sensor by changing the diameter of the MAF housing. This works with cartridge style MAF sensor inserts. The insert can be used in larger (or smaller) diameter ductwork and the new duct diameter entered into the DIYFB configuration. The firmware will then scale the flow data, allowing the MAF sensor to measure higher flow rates than the MAF could in its standard housing.

## Selecting pressure sensors.

![PXL_20230222_045134559](https://user-images.githubusercontent.com/3038710/220845514-4c6c31c9-b356-4f33-a361-758a67cfcfe1.jpg)


You can use a wide range of pressure sensors. There are many different types available that will work. For example there are lots of sensors packaged up for use in Arduino projects on breakout boards that can be used. We have included several different footprints in the PCB to cater for a wider range of sensors. You can also connect them using pin headers.

The biggest consideration when choosing a sensor is the range of the sensor (its Full Scale Deflection or 'FSD'). If the range of the sensor is an order of magnitude larger than the range you need to measure, then the sensor will have a poor resolution as it is only reading across a very small portion of its overall range. This will directly impact the quality and accuracy of the results.

We recommend the NXP MPXV7007DP pressure sensors as they have a range of +/- 7kPa (28"/wg) which is the same range as a professional flow bench.  It should also be noted that the sensor we have chosen will read both positive and negative values. This is important as the bench will change from vacuum to pressure when reversing the air flow to test exhaust port flow. You can still use a regular sensor that only has a vacuum range, however you will need to swap the tubing over when you change flow direction.

An alternative to these are the XGZP6899A007KPDPN (shown above) which also have a +/- 7kPa range. These are manufactured by Sencoch and are available via AliExpresss. It is worth noting however that generally only the 5 or 10 kPa versions are listed, you may need to ask for the 7kPa version. Also be aware that these sensors are not pin compatible with the MPXV7007DP. These will fit the official shield, but just something to bear in mind in case you need to adjust your own custom wiring or shield design.

Absolute pressure sensors can also be used. These are generally used for measuring barometric pressure and so will generally have an ambient reading of 100kPa (typical atmospheric pressure) with the pressure range extending above and below that value. This effectively gives you a +/- range centered around 100kPa

The +/- range is also very useful for pitot probes, which will then display results as high pressure and low pressure areas.


## Selecting Temperature / Humidity / Barometric Sensors

To calculate accurate flow figures the current temperature, humidity and barometric pressure needs to be considered. The BME280 sensor combines all three readings into one sensor. These are readily and cheaply available. You can use any type of BME280 breakout board. We have included pin header layouts for several of the most popular types such as Adafruit and Sparkfun. If you have a different style of breakout board that is not pin compatible you can still use it but you will need to use hookup cables to connect it.

![PXL_20230222_044857392](https://user-images.githubusercontent.com/3038710/220861276-1027833c-b44f-402c-b9ea-84b8991629e8.jpg)


It is important to note that whilst the BM**P**280 is from the same family of sensors, it only measures temperature and barometric pressure so be sure that you are actually buying a BME280 sensor (NOTE the E not P). Many BM**P** sensors are incorrectly labelled as BM**E** sensors on ebay. 


## Selecting a Swirl Encoder

The Swirl Encoder is a two channel quadrature encoder. Any voltage compatible (3.3v) encoder should be suitable. It should also be possible to use 5v encoders if the signals are level shifted down to 3.3v. 

![optical_encoder_pair_kit_for_micro_metal_gearmotors](https://user-images.githubusercontent.com/3038710/221814954-0907bdbb-c36b-44e6-aeb4-c66f90413be5.jpg)

Micro optical encoders like those used on micro metal motors are a good option and are available in 3.3v. They are supplied with a trigger wheel and should be easy to mount on a shaft with small bearings in a 3D printed mount.


NOTE: Swirl is reported as a speed value and will be negative when rotating backwards.


## Web UI

The DIYFB system is designed to be used from a tablet or WiFi enabled device with a web browser. It should work with all modern smartphones, tablets and computers. Google Chrome is the recommended browser.

When building your flow bench it is worth considering purchasing a cheap tablet that can be used as the interface. This is the original design intent.


## Advanced API communications

An API interface is available via the serial communications interface. This allows access to all menu functions via Serial communications. For example; the Arduino serial monitor. All menu commands are available to the API. Additionally there are various diagnostic commands available to the API that are not available to the regular WebUI.

The system can easily be used via the serial monitor to send command and receive data. 

For a full listing of all API commands, please refer to the API section

There is also a HTTP based API. However this still needs some work to bring it up to a usable level. 

The HTTP API is designed to be used by third party devices via the ethernet network and provides for bench controls and data to be accessed remotely. For example this could be used by a device such as a RaspberryPi for data logging, or from a remote PC connection to import data directly into Excel.