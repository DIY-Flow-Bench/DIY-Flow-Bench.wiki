MAF sensor data is handled by a 6th order polynomial calculation. This is implemented within the code using a transfer function. In order for the transfer function to work it must be provided with the 6th order coefficients. These coefficients can be derived from the MAF lookup table.

The MAF lookup table comprises of a table of values in **millivolt : mass flow (KG/h)** format. This table can then be used to calculate the coefficients.


### Adding a MAF sensor

To add support for an additional MAF sensor the sensor data needs to be added to the MafData class. The following data is required.

- MAF Manufacturer and part number
- MAF Output type (voltage / frequency) NOTE only voltage currently supported.
- MAF coefficients or a valid MAF data table that can be used to generate the coefficients
- Original MAF diameter
- Maximum flow value in kg/h
- Discussion thread URL


### Data Scaling

If you are scaling your output from OEM datasheets you may need to translate the output from lbs/hr into kg/hr. To convert from lbs/h to kg/h you can use the following formula:

`1 kg/h = 2.20462 lb/h`

Other conversions that you may need to undertake are

`1 mg/s = 0.0036 kg/h`

You may also need to convert from volts to millivolts:

`millivolts = volts x 1000 `

Once you have created your data file, the mafTransferFunctionGenerator.py file, which can be found in the tools folder can be used to generate the coefficients. The MAF Data must be placed in a file called mafData.json within the tools folder and it must be in JSON format. 

When you run the mafTransferFunctionGenerator.py file, the generated coefficients will be displayed in the terminal and a transfer function graph will be generated that plots the transfer function data against the generated values in the mafData.json file. 

Once you have the required data you can ad dit to the MafData class in mafdata.h

Please also create a discussion thread in the forums for the MAF file and post your data.

Further discussions on MAF data file creation can be found in the forums - https://github.com/DeeEmm/DIY-Flow-Bench/discussions/51

## Frequency Based MAF sensors

Frequency based sensors are currently not supported but will follow the same principle of using a 6th order polynomial calculation and the same transfer function format.

```
{ frequency, mass-flow-rate }
```

When creating a lookup table for a frequency based sensor note that you need to set the **MAFoutputType** variable to `FREQUENCY`. This variable determines how the software processes the raw signal data.

**NOTE:** Frequency based sensors are currently not working in the beta releases but will be included in a future release

## MAF Housing Diameter

Slot style MAF sensors can be used in custom diameter housings. This allows the flow capabilities of the sensor to be increased by increasing the housing diameter.

The MAF data diameter is the MAF housing inner diameter that the flow data relates to. This is generally the OEM housing size.

On the [System Settings](http://diyfb.local/settings) page in the WebUI the MAF Diameter (mm) setting specifies the size of the installed housing.

The code uses the default MAF diameter value stored in the MafData class and the diameter of the installed housing to automatically scale the flow value based on the difference in housing diameters. 

```
OEM housing area : Installed housing area
```

This will work for both larger and smaller than original MAF housings

If either value is set to zero or the two values are the same the calculation is not performed and the original MAF flow data is used. This means that the scaling is only applied if the original diameter is listed in the MAF Data file AND a positive non-standard diameter is entered into the GUI. 