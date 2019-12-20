# Welcome to the DIY-Flow-Bench Page!

## Overview

The DIY Flow Bench is a basic system to measure and display volumetric air flow. It is based around a standard automotive Mass Air Flow sensor and Arduino programmable processor.

The goal is to provide an affordable and easy to build flow bench that generates results comparable with a commercial unit.

Ultimately we plan to develop an Arduino shield that can be built or purchased that will work out-of-the-box with the DIY-Flow-Bench code. This will provide a very quick pathway for non-tech-savvy users to get up and running with a plug-and-play solution. It will also provide a cheap and easy way for those more tech savvy users to build their own controller with PCB files and BOMS made available for those who like to build things at a component level.

### Project Status

- The V1 release is very much a code-only release that aims to tests and validate the basic project and bench design.
- The project is currently in Beta with feature development frozen for the Version 1 release. 
- All new feature requests will be added to the V2 roadmap
- If you want to be part of the beta-test program, please download and build the beta release and report any bugs via the issues system - https://github.com/DeeEmm/DIY-Flow-Bench/issues
- Shield design is penned for the V2 release.
- More details can be found on the project roadmap page

## Pre-Alpha Code

If you just want to hook up a MAF sensor to an Arduino with a basic display, you can follow the connection schema for the current basic pre-alpha version. This is just a very basic sketch but will get you up and running and will provide you a base from which to work. You will need to determine your MAF scaling (the cfm to volts relationship) to be able to display the results in CFM but that's something that you can get from your MAFs datasheet or measure and calculate with some simple tests.

You can download the pre-alpha code from the releases section:

https://github.com/DeeEmm/DIY-Flow-Bench/releases/tag/V.0.1-alpha

## Version 1 (Currently in Beta)

Currently we are developing the code into what we hope will end up as a stable Version 1 release. The V1 branch contains the current Version 1 development. This is the latest 'bleeding edge' version of the project and may or may not be stable or functional at any given time. The Version 1 code is working towards a basic stable codebase and generic hardware design that gives validated, accurate, stable results and can be built by anyone from readily available materials.

You can follow the progress of the V1 release on the Version 1 project page https://github.com/DeeEmm/DIY-Flow-Bench/projects/1

You can download the latest Beta version from the releases section:

https://github.com/DeeEmm/DIY-Flow-Bench/releases


## Version 2

The V2 codebase has not been set up yet as it will use the V1 release as its basis. We have started mapping some items to the V2 release. You can view the progress so far in the project tracker:

https://github.com/DeeEmm/DIY-Flow-Bench/projects/3



## Contribute

If you want to help us with development or testing, please feel free to download the beta release or fork the current V1 repository. 

- All bugs should be reported via the bug tracker - https://github.com/DeeEmm/DIY-Flow-Bench/issues
- Please tag your posts with the Version 1 Project and Version 1 Release tags to help us to find them

Good luck with your build and if you have any questions, feel free to post them up in the issues section labelled as a 'question' or over on the project Facebook page. 

https://www.facebook.com/groups/diyflowbench/



