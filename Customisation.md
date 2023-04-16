## Customising the code

If you want to integrate different MAF or Pressure sensors or compile for different platforms, then you can use the following guides to help you to customise the code.

## Adding a new MAF sensor

MAF sensor data is handled by lookup tables, which makes it very easy to add support for additional MAF sensors. 

The lookup tables are in the format

`{millivolts, milligrams/sec}`

or

`{raw analog, kilograms/hour}`

The data is scaled to remove any fractional part of the value (the part to the right of the decimal point - 0.xx). The scaling factor used is also recorded

This data is stored in arrays in dedicated files within the mafData folder.

You may note that floating point values are not used, eg {1.25v, 2.45cfm}, this helps reduce memory usage and also simplifies data handling.

So to add support for an additional MAF sensor you just need to create a datafile for it. There is an example file that you can copy and use as a template: "mafData/exampleSensor.h". We recommend naming your file using the manufacturer and part number of your MAF, for example: "SIEMENS_5WK9605.h"

If you are scaling your output from OEM datasheets you may need to translate the output from lbs/hr into kg/hr. To convert from lbs/h to kg/h you can use the following formula:

`1 kg/h = 2.20462 lb/h`

Other conversions that you may need to undertake are

`1 mg/s = 0.0036 kg/h`

You may also need to convert from volts to millivolts:

`millivolts = volts x 1000 `

NOTE: If you are using tables found on the net, such as those linked to in the "Reference Information' page, you may find that the scaling is not in 0.25v increments. Don't worry about this, as it is not important. Just create your test file in exactly the same way but use the values that you have.

You can also use raw analog data. To use analog data you will need to ensure that the array is 1024 data points long. This is so that it can be directly compared against the analog MAF output. If you do not have 1024 points of data then it is better to convert the values into millivolts and create a mV/cfm dataset instead as this is not length dependent.

The measured voltage is scaled for whatever the input range, so this can be 0-500 / 0-1024 or 0-10000. The actual range is unimportant as the system will always scale 0-5v to suit the scale of the MAF Data file. For this reason it is important to make sure that whatever values you use equate to 0-5v

Once you have created your data file, all that is left to do is to tell the software to use it. You can do this by adding a file include call, to point at your MAF file. This is done in the configuration file. Just search for 'CONFIGURE MAF' to find the relevant section and look for a statement that looks like this...

`#include 'mafData/sensorPartNumber.h'`

Comment out any other MAF data file include statements and add one to point at your new file. There should only be one such include statement active at any time.

Further discussions on MAF data file creation can be found in the forums - https://diyflowbench.com/forum/mafdata/5-creating-your-maf-data-file#7


## Changing I2C Addresses

If your I2C device uses a different address to the default values set in the code it will be necessary to change the I2C address. The I2C addresses are set within the configuration.h file.


## Scanning for the I2C address of your device

When the flow bench is starting it scans the I2C bus and prints a list of device addresses to the serial monitor.

You can easily check to see what I2C addresses your devices use by connecting the serial monitor and then instigating a reset.