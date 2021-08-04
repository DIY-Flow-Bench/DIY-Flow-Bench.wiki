Operation of the bench is relatively simple. Bench readings can either be taken from the LCD menu screen or via the serial API.

NOTE: This information is superseded on the ESP32 version and will be updated once the ESP version has been merged with the main

## Menu 

The LCD menu items are explained below:

### Main Menu
* Flow - Flow in (cfm)
* PRef - Reference Pressure (in/wg)
* Pitot - Pitot pressure differential (% of PRef)
* AFlow - Adjusted flow (cfm)
* ARef - Adjusted flow target reference pressure (in/wg)
* Baro - Barometric pressure (kPa)
* Temp - Temperature (degrees centigrade)
* RelH - Relative Humidity (%)
* Ver - Software Version
* Bld - Software Build number

### Calibration Menu
* Leak Test Chk - Perform a leak test
* Leak Test Cal - Perform leak test calibration routine
* Cal Flow - Perform MAF calibration routine

### Sensor Test Menu
* MAF - Display MAF sensor Voltage
* Pitot - Display Pitot sensor Voltage
* PRef - Display Reference Pressure sensor Voltage

## Calibration

Before using the bench to take measurements it will need to be calibrated. There are two calibrations that need to be carried out.

1. Leak test calibration
2. Calibration offset.

Both calibration methods are explained in the section called 'Calibration'

Before using the bench each time it is good practice to perform a leak test to check whether there are any air leaks in the system. Air leaks will affect the accuracy of the bench.

## Performing a leak test

Performing a leak test is similar to undertaking the leak test calibration:

- Select 'Leak Test Check' from the 'Settings' menu
- Seal off the end of the test well so that it is air-tight
- Start the bench
- Hit the select button
- The display will compare the current test pressure against that stored in the memory
- If the test pressure is within leakTestTolerance of the stored value, the test will be considered a pass
- The test results are displayed on the screen (Pass / Fail)


## Adjusted Flow

The display shows the flow value at the current reference pressure. If you want to view the flow at alternate reference pressures you can so do using the 'Adjusted Flow' menu item (AFlow). 

To display the flow rate for any given reference pressure value, you must first set the reference pressure in the 'ARef' menu item. You can do this as follows:

- Highlight 'ARef'
- Click the select button
- Use the up/down controls to change the value to the desired setting (in/wg)
- Click the select button again

The Adjusted flow reading will now show the equivalent flow at the selected reference pressure

## Pitot

The 'Pitot' menu item shows the difference between the reference pressure and the pressure seen at the probe end.

This will display both a positive and negative deviation provided that you are using a differential pressure sensor that can handle both pressure and vacuum.

## Software version

You can view the currently installed software and build version under the 'Code Version' and 'Build Version' entries in the 'Settings' menu

If you are running the latest software from the development branch, this will help you to determine if you are up to date. All commits to development branches are labelled with a unique build number that coincides with the this number.


