## Customising the code

If you want to run different display units or integrate different MAF or Pressure sensors or compile for different platforms, then you can use the following guides to help you to customise the code.

## Adding a new MAF sensor

MAF sensor data is handled by lookup tables, which makes it very easy to add support for additional MAF sensors. 

The lookup tables are in the format

`{millivolts, cfm*1000}`

or

`{raw analog, cfm*1000}`

This data is stored in arrays in dedicated files within the mafData folder.

You may note that floating point values are not used, eg {1.25v, 2.45cfm}, this helps reduce memory usage and also simplifies data handling.

So to add support for an additional MAF sensor you just need to create a datafile for it. There is an example file that you can copy and use as a template: "mafData/exampleSensor.h". We recommend naming your file using the manufacturer and part number of your MAF, for example: "SIEMENS_5WK9605.h"

If you are scaling your output from OEM datasheets you may need to translate the output from kg/hr into cfm. To convert from kg/h into CFM you can use the following formula:

`1 kg/h = 0.4803099 ft³/m`

Other conversions that you may need to undertake are

`1 mg/s = 0.00172911 ft³/m`


`1 mg/s = 0.0036 kg/h`

You may also need to convert from volts to millivolts:

`millivolts = volts x 1000 `

NOTE: If you are using tables found on the net, such as those linked to in the "Reference Information' page, you may find that the scaling is not in 0.25v increments. Don't worry about this, as it is not too important. Just create your test file in exactly the same way but use the values that you have. The 0.25v increments are just best practice when creating a new file.

You can also use raw analog data. To use analog data you will need to ensure that the array is 1024 data points long. This is so that it can be directly compared against the analog MAF output. If you do not have 1024 points of data then it is better to convert the values into millivolts and create a mV/cfm dataset instead as this is not length dependent.

Once you have created your data file, all that is left to do is to tell the software to use it. You can do this by adding a file include call, to point at your MAF file. This is done in the configuration file. Just search for 'CONFIGURE MAF' to find the relevant section and look for a statement that looks like this...

`#include 'mafData/sensorPartNumber.h'`

Comment out any other MAF data file include statements and add one to point at your new file. There should only be one such include statement active at any time.

Further discussions on MAF data file creation can be found in the forums - https://diyflowbench.com/forum/mafdata/5-creating-your-maf-data-file#7


~~## Menu System (Displays)~~

~~The project is built pre-configured to use an Arduino Mega 2560 and a standard 4x20 LCD display connected via I2C bus, along with a click wheel encoder as an input device. The display, input device and menu system are all handled by the tcMenu library.~~

~~If you want to change the configuration to utilise a different display or input device, then you can use the tcMenu Designer application to generate a different tcMenu library. No other code changes are required.~~

~~To generate a new tcMenu configuration, first you must download the tcMenuDesign application from the tcMenu GIThub page. Versions are available for all platforms~~

~~https://github.com/davetcc/tcMenu/releases~~

~~1. If you have not done so already, copy the DIY-Flow-Bench project to your local computer.~~
~~2. Open the tcMenu Designer application.~~
~~3. Open the DIY-Flow-Bench project file which you can find in the root of the DIY-Flow-Bench project (it's called menu.emf but may have a different suffix to the name depending on version).~~
~~4. From the tcMenu Designer applications 'Code' menu, select 'Generate Code'. This will open up a dialog.~~
~~5. In the Code Generator dialog you can select the platform, input type and display type.~~
~~6. You can also change the pins and parameters in the lower portion of the dialog.~~
~~7. When you are happy, click on the 'Generate Code' button.~~

~~The application will then re-generate and replace the following files:~~

~~- DIY-Flow-Bench_menu.h~~
~~- DIY-Flow-Bench_menu.cpp~~

~~It should also add any library files needed to your IDE~~

~~If you want to customise the menu any further than this, for example add additional menu items, you can find more information on how to do this over on the tcMenu project page -  https://www.thecoderscorner.com/products/arduino-libraries/tc-menu/~~

NOTE: Menu system superseded in ESP version


## Changing I2C Addresses

If there is a conflict with devices sharing the same I2C address, for example your display and  the BME280, you will need to change the address on one of the units. Generally if this happens the display will show a row of blocks on the top display line when the system boots up.

As there are a variety of displays that may be used, for this instruction I will concentrate on how to change the address on the the BME280 unit. You can also check on the manufacturers website for the display that you have to see how to change the address for that unit.

In short you will need to change the address of the unit (on the unit) and also change the DIYFB code so that it knows what the new address is.

In the case of the Sparkfun BME280 style devices, on the rear of the PCB you will see some solder pads marked ADDR / 1 and 0. Normally the pad marked 1 is joined to centre pad. You will need to cut this trace and then solder the left pad to the centre pad. This will change the address from 0x20 to 0x27.

You then need to change the default address in the configuration file. Search for BME280_I2C_ADDR to find the necessary section.

## Scanning for the I2C address of your device

If your display does not work and you don't know the Address you can scan the I2C addresses using the sketch below


	/*****************************************************
	 * name:I2C_Address
	 * function:read the address of the I2C lcd1602
	 * Connection:
	 * I2C                 UNO 
	 * GND                 GND
	 * VCC                  5V
	 * SDA                  A4(pin20 in mega2560)
	 * SCL                  A5(pin21 in mega2560)
	 * Source: http://wiki.sunfounder.cc/index.php?title=I%C2%B2C_LCD1602
	 ********************************************************/
	
	#include <Wire.h>
	
	void setup()
	{
	  Wire.begin();
	  Serial.begin(9600);
	  Serial.println("\nI2C Scanner");
	}
	void loop()
	{
	  byte error, address;
	  int nDevices;
	  Serial.println("Scanning...");
	  nDevices = 0;
	  for(address = 1; address < 127; address++ )
	  {
	    // The i2c_scanner uses the return value of
	    // the Write.endTransmission to see if
	    // a device did acknowledge to the address.
	    Wire.beginTransmission(address);
	    error = Wire.endTransmission();
	    if (error == 0)
	    {
	      Serial.print("I2C device found at address 0x");
	      if (address<16)
	        Serial.print("0");
	      Serial.print(address,HEX);
	      Serial.println(" !");
	      nDevices++;
	    }
	    else if (error==4)
	    {
	      Serial.print("Unknown error at address 0x");
	      if (address<16)
	        Serial.print("0");
	      Serial.println(address,HEX);
	    }
	  }
	  if (nDevices == 0)
	    Serial.println("No I2C devices found\n");
	  else
	    Serial.println("done\n");
	  delay(5000); // wait 5 seconds for next scan


This code will scan though all 127 possible addresses and report those valid addresses it finds in the serial monitor.