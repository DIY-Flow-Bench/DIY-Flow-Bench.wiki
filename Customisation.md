## Customising the code

If you want to integrate different MAF or Pressure sensors or compile for different platforms, then you can use the following guides to help you to customise the code.

## Adding a new MAF sensor

Please refer to the section on [MAF Data Files](https://github.com/DeeEmm/DIY-Flow-Bench/wiki/MAF-Data-Files)


## Changing I2C Addresses

If your I2C device uses a different address to the default values set in the code it will be necessary to change the I2C address. The I2C addresses are set within the configuration.h file.


## Scanning for the I2C address of your device

When the flow bench is starting it scans the I2C bus and prints a list of device addresses to the serial monitor.

You can easily check to see what I2C addresses your devices use by connecting the serial monitor and then instigating a reset.