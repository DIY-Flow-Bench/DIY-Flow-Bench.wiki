If you are experiencing issues, the following details might be of help

## Serial data API

The serial monitor can be used to view status information as the device operates, this can often give a pretty good idea of the cause of any issues you might be experiencing. It will also report the status of the system as it boots up. If the system stalls or panics the last status information displayed will often give you a very good idea of what the problem may be.

Once the system is running you can also interrogate the controller by sending characters to the serial port. A list of the available status functions can be viewed by sending '?'

## Serial debug data verbose mode

By default the serial monitor only reports basic data. To enable a more verbose output simply send an exclamation mark using the serial terminal, this will toggle verbose mode and display more information.

## Large / erroneous numbers displayed

If the values displayed in the WebUI are out of range or otherwise erroneous it is possible that you have the wrong I2C device addresses set or the ECU cannot read the I2C devices.

To check what I2C devices are being detected take a look at the serial monitor when the device is booting and it will scan and report all device addresses on the I2C network.

## WebUI displays but has no data

If the WebUI appears but no data is displayed it is possible that the unit is experiencing a kernel panic. This is most easily viewed in the serial monitor where the device will report the start sequence but then reboot.

The most common cause for this is incorrect configuration settings. Also check that you have the correct I2C devices enabled

## Support

If you get stuck please feel free to [create a discussion](https://github.com/DeeEmm/DIY-Flow-Bench/discussions/new?category=support) in the forums and we will try to assist you.