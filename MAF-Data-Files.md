MAF sensor data is handled by lookup tables, which makes it very easy to add support for additional MAF sensors.

The lookup tables are in the format

```
{ key, value }
```

**Key** is expressed in Voltage or Frequency depending on the type of MAF sensor.

**Value** is the mass flow value expressed in kg/hour or milligrams/second

This data is stored as an array in a mafData file within the mafData folder.

You may note when looking at the mafData files that floating point values are not used, eg **{1.25v, 2.45cfm}**, this helps reduce memory usage and also simplifies data handling. Other points to note are...

- Keys represent millivolts or hertz.
- Data table length is not fixed 
- Keys do not need to be contiguous nor linear
- Keys do not need to start at zero
- Keys do not need to finish at a specific value

The mafData tables are interrogated by software using the measured sensor value. This value may be voltage or frequency. Essentially whatever value is inputted into the software, will result in the relevant lookup table value being returned from teh table. If an exact match is not found, the output value is interpolated from adjacent results.

### Adding a MAF sensor

To add support for an additional MAF sensor you first need to create a datafile for it. There is an example file that you can copy and use as a template: "mafData/exampleMafData.h" or you can start with an existing sensor file. We recommend naming your file using the manufacturer and part number of your MAF, for example: "SIEMENS_5WK9605.h"

- The 'h' file extension must be retained. This identifies the file as a header file
- Filename should preferably be ALL_CAPS_SNAKE_CASE

Next make sure you set the appropriate values for the following variables

- mafSensorType - This is used by the status dialog (generally same as the filename)
- MAFoutputType - **VOLTAGE** or **FREQUENCY** style MAF sensors are supported
- MAFdataUnit - **KG_H** or **MG_S**

### Data Scaling

If you are scaling your output from OEM datasheets you may need to translate the output from kg/hr into cfm. To convert from kg/h into CFM you can use the following formula:

```1 kg/h = 0.4803099 ft³/m```

Other conversions that you may need to undertake are

```1 mg/s = 0.00172911 ft³/m```

```1 mg/s = 0.0036 kg/h```

You may also need to convert from volts to millivolts:

```millivolts = volts x 1000```

Once you have created your data file, all that is left to do is to tell the software to use it. You can do this by adding a file include call, to point at your MAF file. This is done in the configuration.h file. Just search for 'CONFIGURE MAF' to find the relevant section and look for a statement that looks like this...

```#include 'mafData/YOUR_NEW_MAF_FILE.h'```

Comment out any other MAF data file include statements and add one to point at your new file. There should only be one such include statement active at any time.

Further discussions on MAF data file creation can be found in the forums - https://github.com/DeeEmm/DIY-Flow-Bench/discussions/51

## Frequency Based MAF sensors

Frequency based sensors are supported and use the same lookup table format.

```
{ frequency, mass-flow-rate }
```

When creating a lookup table for a frequency based sensor note that you need to set the **MAFoutputType** variable to `FREQUENCY`. This variable determines how the software processes the raw signal data.