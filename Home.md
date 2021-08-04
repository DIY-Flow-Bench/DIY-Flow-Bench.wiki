# Welcome to the DIY-Flow-Bench WIKI!

## Overview

The DIY Flow Bench is a basic system to measure and display volumetric air flow. The aim of the project is to provide an affordable and easy to build flow bench that generates results comparable with a commercial unit. We also have some features planned that exceed the capabilities of current commercial benches.

![DIY Flow Bench Web Interface](https://user-images.githubusercontent.com/3038710/126745200-fead302f-e0aa-48b6-8165-f72902b1edac.png)

The project is based around a standard automotive Mass Air Flow sensor and ESP32 programmable processor. Support for orifice and pitot style benches is also currently in development. Data is displayed via a web browser interface that can be accessed via WiFi using a computer or tablet. Data can also be accessed via third party systems and apps using a serial API.

The project consists of three distinct parts. The DIYFB firmware, the DIYFB Shield and the Flow bench physical design

### DIYFB Firmware

The firmware runs on an ESP32 processor and runs out of the box without the need to edit any code. Initial setup and configuration is carried out using a direct WiFi connection using AP mode. Configuration is carried out within the web browser. WiFi access details can be set to connect the system to your local WiFi network if desired

The firmware also includes the capability to record and store flow test data in the local file system on the ESP processor. Files can be managed using the in built file manager which supports download and upload capabilities.

### DIYFB Shield

The DIYFB Shield is a custom shield specifically designed for the DIYFB application. It supports a number of different sensors along with inputs and outputs to interface with peripheral equipment. The shield works out-of-the-box with the DIY-Flow-Bench firmware. This provides a very quick pathway for non-tech-savvy users to get up and running with a plug-and-play solution. 

Supplied either fully assembled or as a DIY kit, it can also provide a cheap and easy way for those more tech savvy users to build their own controller with PCB design files and BOMs made available for those who like to build things at a component level.

### Flow Bench Design

The flow bench design is very much user-oriented. There are some basic guidelines in the Wiki on how to put together a simple functional MAF bench using a shopvac as a vac source. However, if you want something a little better you can easily improve on this design by using a larger or multiple vac sources and more complicated bench design employing plenum chambers and reference orifices. There are many such designs available in printed publications and online.

Our [Facebook Page](https://www.facebook.com/groups/diyflowbench) is a really good place to discuss bench design and get some ideas from the community. This is a path well trodden.

The DIYFB project can also easily be retrofitted to existing benches offering existing bench users an upgrade pathway to use the DIYFB project with older style manometer benches or outdated controllers.


## Current Project Status

- ~~V1 Release Candidate is available with feature development frozen for this release. ~~
- The V1RC code is currently being ported to the ESP32 platform and will be launched instead of the original V1RC Arduino code.
- All new feature requests will be added to the V2 roadmap
- The V1 release is a code-only release that aims to test and validate the basic project and physical bench design.
- Shield design is currently in process and will be completed for the V2 release.
- More details on each version can be found below


## Version 1 (Currently RC1)

~~Currently we are developing the code into what we hope will end up as a stable Version 1 release. The code can be found under DIY-Flow-Bench/master. This is the current version of the project and may or may not be stable or functional at any given time. For the most recent stable release please download the latest release from the releases section linked to below.~~

~~The Version 1 project goal is to work towards a basic stable codebase and generic hardware design that gives validated, accurate, stable results and can be built by anyone from readily available materials.~~

Version 1 is currently undergoing testing as a release candidate and can be download from the releases section:

https://github.com/DeeEmm/DIY-Flow-Bench/releases

The version 1 code is also being ported to the ESP32 platform. The ESP32 version does not have an official release yet but is a functional equivalent of the Arduino V1 code. The ESP32 port has the advantage that it can be accessed by WiFi and operated from a web browser.



The current development version can be downloaded from the ESP32 development branch.

[https://github.com/DeeEmm/DIY-Flow-Bench/tree/ESP32](https://github.com/DeeEmm/DIY-Flow-Bench/tree/ESP32)

For updates on the current development status please visit the following discussion

[https://github.com/DeeEmm/DIY-Flow-Bench/discussions/49](https://github.com/DeeEmm/DIY-Flow-Bench/discussions/49)


## Version 2

Work on the V2 codebase has already begun with some changes already integrated into the ESP32 codebase. You can view the progress so far in the project tracker:

Some of the main features planned for V2 are:

- Arduino shield design
- Operate bench from tablet
- Orifice and pitot bench support


https://github.com/DeeEmm/DIY-Flow-Bench/projects/3


## Previous / Archived Versions

### Pre-Alpha Code

If you just want to hook up a MAF sensor to an Arduino with a basic display, you can follow the connection schema for the current basic pre-alpha version. This is just a very basic sketch but will get you up and running and will provide you a base from which to work. You will need to determine your MAF scaling (the cfm to volts relationship) to be able to display the results in CFM but that's something that you can get from your MAFs datasheet or measure and calculate with some simple tests. (Check the forums for help on how to do this)

You can download the pre-alpha code from the releases section:

https://github.com/DeeEmm/DIY-Flow-Bench/releases/tag/V.0.1-alpha


## Contribute

If you want to help us with development or testing, please feel free to download the beta release or fork the current ESP32 repository. 

- All bugs should be reported via the bug tracker - https://github.com/DeeEmm/DIY-Flow-Bench/issues
- Discussions relating to development can be found in the development [forums](https://discord.gg/85uk6dy)

Good luck with your build and if you have any questions, feel free to reach out to us via the forums:

- [https://github.com/DeeEmm/DIY-Flow-Bench/discussions](https://github.com/DeeEmm/DIY-Flow-Bench/discussions)

Or you can see if anyone is online at the Discord help page over at:

- [https://discord.gg/85uk6dy](https://discord.gg/85uk6dy)

Please also feel free to contribute to the discussions on our Facebook page:

- [https://www.facebook.com/groups/diyflowbench/](https://discord.gg/85uk6dy)



