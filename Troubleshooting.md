If you are experiencing issues, the following details might be of help

## Serial debug data / Verbose mode

The serial monitor reports status information as the device operates, this can often give a pretty good idea of the cause of any issues you might be experiencing. By default the serial monitor only reports basic data. To enable a more verbose output simply send an exclamation mark using the serial terminal, this will toggle verbose mode.

## Large / erroneous numbers displayed

If the values displayed in the WebUI are out of range or otherwise erroneous it is possible that you have the wrong I2C device addresses set or the ECU cannot read the I2C devices.

To check what I2C devices are being detected take a look at the serial monitor when the device is booting and it will scan and report all devices on the I2C network.

## WebUI displays but has no data

If the unit starts to boot up but then appears to stop it is most likely experiencing a kernel panic. This is most easily viewed in the serial monitor where the device will start to report the start sequence but reboot before it completes.

The most common cause for this is incorrect configuration settings. Check that you have the correct I2C devices enabled