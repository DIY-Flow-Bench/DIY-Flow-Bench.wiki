## UPDATE: 

Covid has had a big impact on this project but the project is still alive and I am currently still working on active development with a port to the ESP32 platform which will offer an easier to implement and higher quality user interface and data logging.




***


## Version 1 
_Completed Aug 2020_

Basic functional flow bench controller with DIY hardware

The code development was completed in August 2020 but peer validation testing was unable to be finalised due to the impact of Covid

The V1 Project archive can be viewed at

https://github.com/DeeEmm/DIY-Flow-Bench/projects/1



## ESP32 Port
_Estimated ETA - Q4 2021_

At the time of this update (July 2021) I have created a functional port of the V1 code to the ESP32 platform that can be used via the serial API interface. I have also started putting together a web based UI along with WiFi management to round off the code changes. At this point the code will be peer tested and merged into the main branch.

Current progress on this project can be viewed at

https://github.com/DeeEmm/DIY-Flow-Bench/projects/4

I have also started work on developing the shield. I will announce when this is available to purchase.

Peer validation testing will be continued on the ESP32 branch of the project



## Version 2 
_Revised ETA - Q4 2021_

This version incorporates the finalisation of the hardware platform along with development of some additional software features. 

- Basic hardware layout and design & development of PCB & housing (Shield)
- Expansion of basic feature-set
- Data logging / data export
- Support for additional sensors
- Adjust scaling for linear MAF sensors
- Allow for mapping / lookup table for non-linear MAF sensors
- Support for differential pressure style benches

Current progress of the V2 project along with a full list of items can be viewed at 

https://github.com/DeeEmm/DIY-Flow-Bench/projects/3


## Version 3 and beyond
_Estimated ETA - Q1 2022+_

V3 builds on the groundwork of the other versions with further software development including advanced features and community requested enhancements.

- Automated reference pressure control
- Automated valve operation using stepper motor
- Automated flow mapping 
- Additional communication protocols (Wifi / network connectivity)
- Remote operation 