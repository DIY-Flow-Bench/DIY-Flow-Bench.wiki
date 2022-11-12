The DIYFB project is based on an ESP32 processor and a custom interface PCB commonly referred to as a 'shield'.

![IMG_20210903_143919](https://user-images.githubusercontent.com/3038710/133922482-57e8bf98-d6d8-48c3-bd36-64670b8195fd.jpg)

Shields are currently undergoing beta testing and will be available soon.

![IMG_20210903_143926](https://user-images.githubusercontent.com/3038710/133922503-b599dd03-3b62-4afd-a93f-ea157dc72cbf.jpg)

Shields will be available either fully assembled or purchased in kit form which includes the PCB along with the relevant components.

You can also make your own shield from scratch if you wish.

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

It is also possible to use discrete analog inputs instead of the I2C BME / ADS devices. This allows for support of a variety of third party sensors.

All Sensor configurations are provided for within the standard code and can be configured within a single configuration file.