MAF sensor data is handled by lookup tables, which makes it very easy to add support for additional MAF sensors.

The lookup tables are in the format

```
{ key, value }
```

**Key** is expressed in Voltage or Frequency depending on the type of MAF sensor.

**Value** is a scaled integer value representing kg/hour or milligrams/second

This data is stored as an array in a mafData file within the mafData folder.

You may note when looking at the mafData files that floating point values are not used, eg **{1.25v, 2.45cfm}**, this helps reduce memory usage and also simplifies data handling. The values are scaled to remove the fractional part and the scale factor used is recorded in the MAF Data file.

Other points to note are...

- Keys represent millivolts or hertz.
- For voltage based sensors the firmware will scale the key range to match 0-5v 
- For frequency based sensors the firmware will scale the key range to match 0-12kHz
- Data table length is not fixed 
- Keys do not need to be contiguous nor linear
- Keys do not need to finish at a specific value
- Keys do however need to start at zero and span the entire sensor range (0-5v / 0-12kHz)

The mafData tables are interrogated by software using the measured sensor value. Essentially whatever value is inputted into the software will result in the relevant lookup table value being returned from the table. If an exact match is not found, the output value is interpolated from adjacent results.


### Adding a MAF sensor

To add support for an additional MAF sensor you first need to create a datafile for it. There is an example file that you can copy and use as a template: "mafData/exampleMafData.h" or you can start with an existing sensor file. We recommend naming your file using the manufacturer and part number of your MAF, for example: "SIEMENS_5WK9605.h"

- The 'cpp' file extension must be retained. This identifies the file as a code file
- Filename should preferably be ALL_CAPS_SNAKE_CASE and include both the manufacturer and part number

Next make sure you set the appropriate values for the following variables

- mafSensorType - This is used by the status dialog (generally same as the filename)
- MAFoutputType - **VOLTAGE** or **FREQUENCY** style MAF sensors are supported
- MAFdataUnit - **KG_H** or **MG_S**
- mafScaling - scaling used to convert data value to integer
- mafDiameter - integer value for MAF housing inner diameter in mm

### Data Scaling

If you are scaling your output from OEM datasheets you may need to translate the output from lbs/hr into kg/hr. To convert from lbs/h to kg/h you can use the following formula:

`1 kg/h = 2.20462 lb/h`

Other conversions that you may need to undertake are

`1 mg/s = 0.0036 kg/h`

You may also need to convert from volts to millivolts:

`millivolts = volts x 1000 `

It is important to scale the value to remove any fractional part (0.xx) and return an integer value. You can use any scale factor that you need, but you must ensure that the 'mafScaling' value is set correctly so that the MAFData can be converted back into its original kg/h or mg/s value.

Once you have created your data file, all that is left to do is to tell the software to use it. You can do this by adding a file include call, to point at your MAF file. This is done in the configuration.h file. Just search for 'CONFIGURE MAF' to find the relevant section and look for a statement that looks like this...

```#include 'mafData/YOUR_NEW_MAF_FILE.cpp'```

Comment out any other MAF data file include statements and add one to point at your new file. There should only be one such include statement active at any time.

Further discussions on MAF data file creation can be found in the forums - https://github.com/DeeEmm/DIY-Flow-Bench/discussions/51

## Frequency Based MAF sensors

Frequency based sensors are supported and use the same lookup table format.

```
{ frequency, mass-flow-rate }
```

When creating a lookup table for a frequency based sensor note that you need to set the **MAFoutputType** variable to `FREQUENCY`. This variable determines how the software processes the raw signal data.

**NOTE:** Frequency based sensors are currently not working in the beta releases but will be fixed for the final release

## MAF Housing Diameter

Slot style MAF sensors can be used in custom diameter housings. This allows the flow capabilities of the sensor to be increased by increasing the housing diameter.

The MAF data files contain the MAF housing inner diameter that the flow data relates to. This is generally the OEM housing size.

On the configuration page in the WebUI there is a MAF Diameter setting. This is the size of the installed housing.

<img width="728" alt="Screenshot 2023-04-04 at 11 54 16 am" src="https://user-images.githubusercontent.com/3038710/229670725-12a58ccd-a0ac-45be-bf00-8ee7a864fa70.png">

The code then automatically scales the flow value based on the difference in housing diameters using these two values

```
OEM housing area : Installed housing area
```

This will work for both larger and smaller than original MAF housings

If either value is set to zero or the two values are the same the calculation is not performed and the original MAF flow data is used. This means that the scaling is only applied if the original diameter is listed in the MAF Data file AND a positive non-standard diameter is entered into the GUI. 