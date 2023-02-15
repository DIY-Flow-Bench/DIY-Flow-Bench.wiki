## Overview

The DIYFB project is based on an ESP32 microcontroller and a custom interface PCB commonly referred to as a 'shield'. The shield is a PCB that the microcontroller plugs into and houses all of the electronic circuitry that makes the project work.

The official DIYFB Shield is designed to work with the WEMOS D1 R32 microprocessor and is tailored to its unique pin layout. Whilst other ESP32 based microprocessors may share a similar UNO style footprint, they will most likely not work with the shield as the pin functions are not common.

## Build your own Shield

It is not too hard to build your own shield. In fact you can purchase a kit that allows you to assemble your own shield based on the official DIYFB shield design. Note that this shield will only work with the Wemos D1 R32.

If you want to use a different microprocessor, you can also build a custom shield. You can use the DIYFB PCB schematics as a starting point and then tailor component and pin locations to suit the microprocessor that you wish to use. You can then use a PCB manufacturing service such as JLPCB to make the PCB for you.


## Official DIYFB Shield

![IMG_20210903_143919](https://user-images.githubusercontent.com/3038710/133922482-57e8bf98-d6d8-48c3-bd36-64670b8195fd.jpg)

Shields are currently undergoing beta testing and will be available soon.

![IMG_20210903_143926](https://user-images.githubusercontent.com/3038710/133922503-b599dd03-3b62-4afd-a93f-ea157dc72cbf.jpg)

Shields will be available fully assembled or in kit form which includes the PCB along with the relevant components.

The shield houses the necessary sensors and signal conditioning circuitry to allow the sensors to be read by the processor. 

The following sensors are supported by I2C and are included on the shield:

- BME280 Barometric pressure sensor
- BME280 Temperature sensor
- BME280 Relative humidity sensor
- ADC1115 > MAF Sensor
- ADC1115 > Reference pressure sensor 
- ADC1115 > Pitot differential pressure sensor
- ADC1115 > Orifice differential pressure sensor

In addition to this the following circuits are provided

- DRV4988 Stepper motor driver
- PWM output for fan speed reference 
- Relay outputs for fan motor control
- Orifice decode for pressure drop benches

- SPI Serial programming interface (Serial0)
- Serial input for API control (Serial0)
- Serial input for external gauge (Serial1)

It is also possible to use discrete analog inputs instead of the I2C BME / ADS devices. This allows for support of a variety of third party sensors. Using discrete inputs will require that you remap the GPIO. You will also need to forfeit some other functionality to free up the pins.

## Pin Mapping

All Sensor configurations are provided for within the standard code and can be configured within a single configuration file.

You can easily create your own custom pin configurations using the included maps as a template.