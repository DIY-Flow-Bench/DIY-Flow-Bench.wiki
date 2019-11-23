# Welcome to the DIY-Flow-Bench wiki!

The DIY Flow Bench is a basic system to measure and display volumetric air flow. It is based around a standard automotive Mass Air Flow sensor and Arduino programmable processor.

The goal is to provide an affordable and easy to build flow bench that generates results comparable with a commercial unit.

# Project Status

The project is currently very much in its alpha stage with basic feature development for both hardware and software still in progress.

If you want to hook up a MAF sensor to an Arduino with a basic display, you can follow the connection schema for the current stable version in the repository and download the corresponding Arduino sketch. The Master branch contains the current stable version. This is just a very basic sketch but will get you up and running.

The V1 branch contains the current Version 1 development. This is the latest 'bleeding edge' version of the project and may or may not be stable or functional at any given time. The Version 1 code is working towards a basic stable codebase and generic hardware design that gives accurate, stable results and can be built by anyone from readily available materials.

If you want to help us with development, please get in touch with one of the project admins and we can discuss areas where we need help. You do not need to be a coder to contribute to the project as there are a variety of different aspects related to both building and using a flow bench that need to be worked on. We also need help with things like project documentation and validation too.

This Wiki will be added to as the project grows.

(11/2019). UPDATE!! After interest in the project small team has been formed to work towards a stable Version 1 release. We currently only number three, but things are already moving a lot faster than previously. :)

Current status of the project can be viewed on the Version 1 project page https://github.com/DeeEmm/DIY-Flow-Bench/projects/1

# Roadmap

A basic outline of what we would like to achieve...

## Version 1
_ETA Q1 2020

- Integration of the flow measurement sensor and generation of basic CFM readout 
- Integration of differential pressure sensors for measurement of reference source / Pitot tubes
- Basic hardware layout and design
- Validation of accuracy and repeatability of design
- Finalisation of basic feature-set (calibration / reference pressure conversion / etc)
- Development of PCB & housing (Arduino shield)

## Version 2 
_ETA - Q2 2020_

- Expansion of basic feature-set
- Data logging / data export (SD card support)
- Support for additional displays
- Support for additional sensors

## Version 3 and beyond
_ETA - Q3 2020+_

- Automated reference pressure control
- Automated valve operation using stepper motor
- Automated flow mapping 
- Additional communication protocols (Wifi / network connectivity)
- Remote operation 