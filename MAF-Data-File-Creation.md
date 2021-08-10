MAF sensor data is handled by lookup tables, which makes it very easy to add support for additional MAF sensors.

The lookup tables are in the format

```{millivolts, cfm*1000}```

or

```{raw analog, cfm*1000}```

This data is stored in arrays in dedicated files within the mafData folder.

You may note that floating point values are not used, eg {1.25v, 2.45cfm}, this helps reduce memory usage and also simplifies data handling.

So to add support for an additional MAF sensor you just need to create a datafile for it. There is an example file that you can copy and use as a template: "mafData/exampleSensor.h". We recommend naming your file using the manufacturer and part number of your MAF, for example: "SIEMENS_5WK9605.h"

If you are scaling your output from OEM datasheets you may need to translate the output from kg/hr into cfm. To convert from kg/h into CFM you can use the following formula:

```1 kg/h = 0.4803099 ft³/m```

Other conversions that you may need to undertake are

```1 mg/s = 0.00172911 ft³/m```

```1 mg/s = 0.0036 kg/h```

You may also need to convert from volts to millivolts:

```millivolts = volts x 1000```

NOTE: If you are using tables found on the net, such as those linked to in the "Reference Information' page, you may find that the scaling is not in 0.25v increments. Don't worry about this, as it is not too important. Just create your test file in exactly the same way but use the values that you have. The 0.25v increments are just best practice when creating a new file.

You can also use raw analog data. To use analog data you will need to ensure that the array is 1024 data points long. This is so that it can be directly compared against the analog MAF output. If you do not have 1024 points of data then it is better to convert the values into millivolts and create a mV/cfm dataset instead as this is not length dependent.

Once you have created your data file, all that is left to do is to tell the software to use it. You can do this by adding a file include call, to point at your MAF file. This is done in the configuration file. Just search for 'CONFIGURE MAF' to find the relevant section and look for a statement that looks like this...

```#include 'mafData/sensorPartNumber.h'```

Comment out any other MAF data file include statements and add one to point at your new file. There should only be one such include statement active at any time.

Further discussions on MAF data file creation can be found in the forums - https://github.com/DeeEmm/DIY-Flow-Bench/discussions/51

## Frequency Based MAF sensors

Currently the software does not support frequency based MAF sensors although this is a task planned for the future