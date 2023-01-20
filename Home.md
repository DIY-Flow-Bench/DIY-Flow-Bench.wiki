# Welcome to the DIY-Flow-Bench WIKI!

## Overview

The DIY Flow Bench is a basic system to measure and display volumetric air flow. The aim of the project is to provide an affordable and easy to build flow bench from readily available components that generates results comparable with a commercial unit. We also have some features planned that exceed the capabilities of current commercial benches.

![DIY Flow Bench Web Interface](https://user-images.githubusercontent.com/3038710/126745200-fead302f-e0aa-48b6-8165-f72902b1edac.png)

The project is based around a standard automotive Mass Air Flow sensor and ESP32 programmable processor. Support for orifice and pitot style benches is also planned. Data is displayed via a web browser interface that can be accessed via WiFi using a computer or tablet. Data can also be accessed via third party systems and apps using a serial API.

The project consists of three distinct parts. The DIYFB firmware, the DIYFB Shield and the Flow bench physical design

### DIYFB Firmware

The firmware runs on an ESP32 processor and runs out of the box with the DIYFB Shield. Initial setup and configuration is carried out using a direct WiFi connection using direct Access Point mode. Configuration is carried out within the web browser. WiFi access details can be set to connect the system to your local WiFi network if desired.

The firmware also includes the capability to record and store flow test data in the local file system on the ESP processor. Files can be managed using the in built file manager which supports download and upload capabilities.

The firmware can also be configured to work with other hardware or DIY Shields by remapping the pins and configuring different input methods within a single configuration file. 


### DIYFB Shield

The DIYFB Shield is a custom shield specifically designed for the DIYFB application. It supports a number of different sensors along with inputs and outputs to interface with peripheral equipment. The shield works out-of-the-box with the DIY-Flow-Bench firmware. This provides a very quick pathway for non-tech-savvy users to get up and running with a plug-and-play solution. 

Supplied either fully assembled or as a DIY kit, it can also provide a cheap and easy way for those more tech savvy users to build their own controller with PCB design files and BOMs made available for those who like to build things at a component level. 

Currently the shield is still in beta with an initial release planned to coincide with the code launch.

The application can also be used with DIY shields or breadboarded solutions by remapping the pins and configuring different input methods.


### Flow Bench Design

The flow bench design is very much user-oriented. There are some basic guidelines in the Wiki on how to put together a simple functional MAF bench using a shopvac as a vac source. In its simplest form this is essentially a length of tube with the MAF sensor mounted in the middle, the vac source at one end and the test object at the other.

However, if you want something a little better you can easily improve on this design by using a larger or multiple vac sources and more complicated bench design employing plenum chambers and reference orifices. There are many such designs available in printed publications and online. 

A good place to start is our [Technical reference](https://github.com/DeeEmm/DIY-Flow-Bench/wiki/Reference-Information) section where we have captured some web based info including basic bench designs that should help you get started.

We also have a [discussion forum](https://github.com/DeeEmm/DIY-Flow-Bench/discussions) where you can ask questions or read through previous discussion threads.

Our [Facebook Page](https://www.facebook.com/groups/diyflowbench) is also a really good place to discuss bench design and get some ideas from the community. This is a path well trodden and there are many members that have built their own benches.

The DIYFB project can also easily be retrofitted to existing benches offering existing bench users an upgrade pathway to use the DIYFB project with older style manometer benches or to replace outdated controllers. 



## Current Project Status

For the current project status please check the discussions section for the most recent Project Update Announcement

- V2 Release Candidate is available for download with feature development frozen for this release
- Shield manufacture is currently in beta and the final version will be completed for the V2.1 release.
- More details on each version can be found below

## Version 2.0

This is the ESP32 port of the original Arduino code. The current release candidate is available for download from the [releases page](https://github.com/DeeEmm/DIY-Flow-Bench/releases)

Key features of this release are

- Operate bench from tablet / computer / phone
- Port to ESP32 platform
- Improved calibration functionality


## Version 2.1

Work on the V2.1 codebase is in progress. The planned launch date has unfortunately been delayed several times due to Covid and other factors (life). Final development is currently in progress. There will be a further period of review and testing before the official launch of the V2.1 release when the current code is finalised. Most major new features have been pushed back to later releases with the focus now being on getting a stable release finished.

You can view the progress so far in the project tracker:

https://github.com/DeeEmm/DIY-Flow-Bench/projects/3


## Previous / Archived Versions

Please see the [Archived Versions](https://github.com/DeeEmm/DIY-Flow-Bench/wiki/Archived-Versions) section


## Contribute

If you want to help us with development or testing, please feel free to download the beta release or fork the current ESP32 repository. 

- All bugs should be reported via the bug tracker - https://github.com/DeeEmm/DIY-Flow-Bench/issues
- Discussions relating to development can be found in the development [forums](https://discord.gg/85uk6dy)

Good luck with your build and if you have any questions, feel free to reach out to us via the forums:

- [https://github.com/DeeEmm/DIY-Flow-Bench/discussions](https://github.com/DeeEmm/DIY-Flow-Bench/discussions)

Or you can see if anyone is online at the Discord help page over at:

- [https://discord.gg/eAbktJj](https://discord.gg/eAbktJj)

Please also feel free to contribute to the discussions on our Facebook page:

- [https://www.facebook.com/groups/diyflowbench/](https://www.facebook.com/groups/diyflowbench/)



