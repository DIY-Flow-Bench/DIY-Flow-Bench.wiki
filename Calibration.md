## Calibrating your flow bench

Once your bench is up and running you will need to calibrate it. Calibration is the process by which the software can determine whether the results measured by the MAF are accurate. 

There are three calibration processes that need to be undertaken.

1. Sensor Calibration
2. Leak test calibration
3. Flow offset calibration


## Sensor Calibration

The sensor calibration is the initial setup that needs to be undertaken that ensure that all of your sensors are zeroed out correctly. The reason for doing this is that differences in manufacturing tolerances mean that not all components are made exactly the same and so there will be small differences between components that result in slightly different characteristics. When all put together, these differences in characteristics affect the measured values and so it is important to take the differences into account and adjust the system so that each sensor circuit reads zero when at rest.

The method for doing this is fairly simple. Within configuration.h you will note that there are 'TRIM_POT' values for each of the sensors. These trim pots are just like physical trim potentiometers that allow you to trim the value of the sensor channel, except you trim these with your keyboard and not a screwdriver.

Simply adjust the values of the relevant TRIM_POT until the value you see displayed in the API or on the GUI is zero.

## Leak test calibration

The leak test calibration is required so that you can undertake a leak test. Leaks tests are very important and help you to ensure that your bench accuracy is maintained.

The leak test calibration records the vacuum value with the bench inlet completely sealed off. By recording this value, tests can then be conducted later to check if there are any leaks in the bench.

### Set leak test value

To undertake a leak test calibration you will need to do the following


- Seal off the end of the test well so that it is air-tight
- Start the bench
- Hit the 'Set Leak Test' button on the configuration page
- The current vacuum value will be stored in memory and also displayed on the screen

### Check leak test value

To test the bench for leak test simply do the following

- Seal off the end of the test well so that it is air-tight
- Start the bench
- The system will automatically detect that you are undertaking a leak test.
- The Reference Pressure display will turn green if the test is within limits or red if a leak is detected.
- The system compares the current Reference Pressure against the stored value using the _Leak Test Tolerance_ set in the configuration settings


_TIP: This test will also work with test piece on and the valve closed. So at start of each test, the user should see a green 'go' light when the valve is closed indicating that there are no leaks_


## Flow calibration offset

The Flow offset calibration records the difference between what your MAF thinks it is flowing, and what the bench is actually flowing

Calibration involves using an orifice with a known flow rate and then comparing this to the measured value. If there is difference, the system will record an offset that is then used to adjust all future measured values.

The calibration orifice needs to be very accurate and produce a known flow value. Whilst calibrated orifice plates are the most accurate way to do this and are certainly the best way to calibrate a bench with a high reference pressure, for the basic shop vac style bench we suggest the use of a regular compact disc as this has a standardised holes size and is readily available worldwide. Using a CD negates the need for either buying a calibration orifice plate or accurately making one.

The flow rate for a standard CD is: 14.4cfm @ 10"/wg

To calibrate the bench use the following procedure

- Turn on bench and perform leak-down test to make sure that there are no leaks
- Place CD over bench inlet, making sure that there is an airtight seal between the CD and the bench
- Turn on the vacuum source and once the bench has stabilised hit the Calibrate button on the config screen to record the results.
- The calibration offset will be displayed on the screen.

You can change the orifice reference values on the configurations screen. Simply enter and save the values that are appropriate for your calibration orifice.


## Calibrating Sensors

To address differences between the sensor value and the actual value, software 'trimpots' are available on each of the sensor input channels. These trimpots allow you to trim the value by adding an offset to the measured value.

For example...

```
double mafMillivolts = (mafFlowRaw * (_hardware.getSupplyMillivolts() / 4095.0)) * 1000;
mafMillivolts += MAF_TRIMPOT;
return mafMillivolts;
```

The correct trimpot value can be determined by measuring the sensor output voltage and comparing it to the calculated voltage returned by the API. The trimport should be set to the difference between these two values to bring the calculated value in-line.

Ideally this procedure should form part of the initial calibration when setting up your shield.