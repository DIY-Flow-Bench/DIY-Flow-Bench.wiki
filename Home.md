# Welcome to the DIY-Flow-Bench WIKI!

## Overview

The DIY Flow Bench is a basic system to measure and display volumetric air flow. It is based around a standard automotive Mass Air Flow sensor and Arduino programmable processor.

The goal is to provide an affordable and easy to build flow bench that generates results comparable with a commercial unit.

Ultimately we plan to develop an Arduino shield that can be built or purchased that will work out-of-the-box with the DIY-Flow-Bench code. This will provide a very quick pathway for non-tech-savvy users to get up and running with a plug-and-play solution. It will also provide a cheap and easy way for those more tech savvy users to build their own controller with PCB files and BOMS made available for those who like to build things at a component level.

### Project Status

- V1 is currently in Beta with feature development frozen for this release. 
- All new feature requests will be added to the V2 roadmap
- The V1 release is a code-only release that aims to test and validate the basic project and physical bench design.
- Shield design is penned for the V2 release.
- More details on each version can be found below


## Pre-Alpha Code

If you just want to hook up a MAF sensor to an Arduino with a basic display, you can follow the connection schema for the current basic pre-alpha version. This is just a very basic sketch but will get you up and running and will provide you a base from which to work. You will need to determine your MAF scaling (the cfm to volts relationship) to be able to display the results in CFM but that's something that you can get from your MAFs datasheet or measure and calculate with some simple tests. (Check the forums for help on how to do this)

You can download the pre-alpha code from the releases section:

https://github.com/DeeEmm/DIY-Flow-Bench/releases/tag/V.0.1-alpha


## Version 1 (Currently RC1)

~~Currently we are developing the code into what we hope will end up as a stable Version 1 release. The code can be found under DIY-Flow-Bench/master. This is the current version of the project and may or may not be stable or functional at any given time. For the most recent stable release please download the latest release from the releases section linked to below.~~

~~The Version 1 project goal is to work towards a basic stable codebase and generic hardware design that gives validated, accurate, stable results and can be built by anyone from readily available materials.~~

Version 1 is currently undergoing testing as a release candidate and can be download from the releases section:

https://github.com/DeeEmm/DIY-Flow-Bench/releases

The version 1 code is also being ported to the ESP32 platform. The ESP32 version does not have an official release yet but is a functional equivalent of the Arduino V1 code. The ESP32 port has the advantage that it can be accessed by WiFi and operated from a web browser.

![DIY Flow Bench Web Interface](https://user-images.githubusercontent.com/3038710/126091666-33bf415b-cd2f-4015-b568-343fee437dcc.png)

The current development version can be downloaded from the ESP32 development branch.

[https://github.com/DeeEmm/DIY-Flow-Bench/tree/ESP32](https://github.com/DeeEmm/DIY-Flow-Bench/tree/ESP32)

For updates on the current development status please visit the following discussion

[https://github.com/DeeEmm/DIY-Flow-Bench/discussions/49](https://github.com/DeeEmm/DIY-Flow-Bench/discussions/49)


## Version 2

Work on the V2 codebase has already begun with some changes already integrated into the ESP32 codebase. You can view the progress so far in the project tracker:

Some of the main features planned for V2 are:

- Arduino shield design
- Operate bench from tablet
- Orifice bench support


https://github.com/DeeEmm/DIY-Flow-Bench/projects/3



## Contribute

If you want to help us with development or testing, please feel free to download the beta release or fork the current V1 repository. 

- All bugs should be reported via the bug tracker - https://github.com/DeeEmm/DIY-Flow-Bench/issues
- Please tag your posts with the Version 1 Project and Version 1 Release tags to help us to find them
- Discussions relating to development can be found in the development forums over at https://diyflowbench.com/forum/development

Good luck with your build and if you have any questions, feel free to reach out to us via the forums:

https://diyflowbench.com/forum

Or you can see if anyone is online at the Discord help page over at:

https://discord.gg/85uk6dy

Please also feel free to contribute to the discussions on our Facebook page:

https://www.facebook.com/groups/diyflowbench/



