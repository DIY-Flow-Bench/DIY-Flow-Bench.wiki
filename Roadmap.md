## UPDATE: 

Covid has had a big impact on this project but the project is still alive and I am picking up on active development with a port to the ESP32 platform which will offer an easier to implement and higher quality UI and data logging.

At the time of this update (July 2021) I have created a functional port that can be used via the serial API interface. My next steps are to create a web based UI along with WiFi management to round off the code changes. At this point the code will be peer tested and likely be merged into the main branch.

I have also started work on developing the shield. I will announce when this is available to purchase.


***


## Version 1
_Estimated ETA - Q3 2020_

The V1 release is aimed at creating a basic functional flow bench. This comprises of determining hardware requirements and testing different setups to validate the repeatability and accuracy of a MAF based flow bench.

The basic bench design comprises of a MAF sensor mounted in a flow tube connected to the test piece. The other end of the flow tube is connected to the vacuum source. The MAF sensor signal is processed and scaled by an Arduino based controller to display the flow rate in CFM.

The V1 project focus is to determine a repeatable hardware design along with a basic MAF interface that will display flow results in CFM. It is important that the hardware design can be easily replicated and produces the same results for a variety of vacuum sources and setups. Results should be verified with calibrated orifice plates. Successful validation of results across several benches is required.

The project comprises of the following key outcomes:

- Integration of the flow measurement sensor (MAF)
- Display flow rate in CFM
- Integration of differential pressure gauge
- Integration of basic 4 x 20 display
- Display reference pressure value IN/WG
- Calibrate to orifice plate / reference pressure
- Display calibration data
- Startup test (Leak test)
- Integration of differential pressure sensors for measurement of reference source / Pitot tubes
- Validation of accuracy and repeatability of design
- 3rd party calibration of test orifices
- Calibration of bench to test orifice
- Verification of correct flow rates for other test orifice sizes
- Results obtained from more than one system
- Finalisation of basic feature-set (calibration / reference pressure conversion / etc)


## Version 2 
_Estimated ETA - Q4 2020_

- Development of PCB & housing (Arduino shield)
- Basic hardware layout and design
- Expansion of basic feature-set
- Data logging / data export (SD card support)
- Support for additional displays
- Support for additional sensors
- Adjust scaling for linear MAF sensors
- Allow for mapping / lookup table for non-linear MAF sensors


## Version 3 and beyond
_Estimated ETA - Q1 2021+_

- Automated reference pressure control
- Automated valve operation using stepper motor
- Automated flow mapping 
- Additional communication protocols (Wifi / network connectivity)
- Remote operation 