# Roadmap

A basic outline of what we would like to achieve...

## Version 1
_Estimated ETA - Q1 2020_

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
- Basic hardware layout and design
- Validation of accuracy and repeatability of design
- 3rd party calibration of test orifices
- Calibration of bench to test orifice
- Verification of correct flow rates for other test orifice sizes
- Results obtained from more than one system
- Finalisation of basic feature-set (calibration / reference pressure conversion / etc)
- Development of PCB & housing (Arduino shield)


## Version 2 
__Estimated ETA - Q2 2020_

- Expansion of basic feature-set
- Data logging / data export (SD card support)
- Support for additional displays
- Support for additional sensors
- Adjust scaling for linear MAF sensors
- Allow for mapping / lookup table for non-linear MAF sensors


## Version 3 and beyond
__Estimated ETA - Q3 2020+_

- Automated reference pressure control
- Automated valve operation using stepper motor
- Automated flow mapping 
- Additional communication protocols (Wifi / network connectivity)
- Remote operation 