If you are already familiar with the ESP32 platform or already have your programming environment setup to handle the ESP32 platform, you can jump right in with this quick start guide.

## Requirements

DIYFB runs on the ESP32 platform. We recommend using the Wemos D1 as this is compatible with the official DIY-Flow-Bench shield, but you should be able to easily port the code to any other ESP32 board with at least 4meg of memory.

## Hardware setup

### Bare bones setup

Out of the box the DIYFB controller is set up to work with the ACDELCO_92281162 (LS2) MAF sensor. No other sensors are required to be able to generate flow readings. Temperature, Humidity and Barometric sensor readings can be set to a fixed value that can be configured in the configuration.h file. 

It is worth familiarising yourself with the [MAF Data File](https://github.com/DeeEmm/DIY-Flow-Bench/wiki/MAF-Data-Files) page if you are considering running a different style of MAF sensor as there are some caveats to be aware of.

_NOTE: Temperature, Humidity and Barometric sensor values are required to convert from Mass flow to volumetric flow._

### Recommended setup

As a minimum the BME280 environmental sensor, with a MAF sensor connected to an analog input will generate usable results and allow you to view the results in CFM. The drawback here is that the ESP32 only has a 12 bit ADC and so input resolution is inferior compared to running a dedicated ADC.

The recommended setup is therefore to use an ADS1115 ADC. This has a 16 bit resolution. To be able to hook this up to the ESP32 along with the BME280, you will need to use a logic level shifter such as the PCA9306. This is to allow the ADS1115 to run at 5volts to match the MAF sensor whilst still being able to connect to the ESP32 and BME280, which are both 3.3v devices.

### Additional sensors. 

The reference pressure sensor is not needed to read the flow from the MAF sensor, however it is advisable to consider using one if you want to ensure repeatable results or compare your results with other benches. It will also allow you to display in standardised units. Being able to use a repeatable reference pressure ensures that all of your tests utilise the same parameters which eliminates environmental factors. The Reference pressure sensor can be connected to input 2 of the ADS1115

The addition of the reference pressure sensor along with temperature, humidity and barometric pressure also allows you to use the conversion features built into the software, this includes converting between reference pressures, international standards and converting from mass flow (kg/h) to volumetric flow (cfm) which is a more meaningful metric. If you are using fixed values for these sensors then you will need to ensure that the values are correct at the time of undertaking your readings. Obviously the best solution is to consider integrating these sensors into your build so that these values are always current and accurate.

### Differential Flow Benches

If you are using the DIYFB controller on an orifice or pitot style bench then the additional sensors along with a differential pressure sensor are required to be able to calculate the flow values.

All sensors are supported on the official DIYFB Shield.


## Software setup

- Download the current DIYFB release from the [Releases page](https://github.com/DeeEmm/DIY-Flow-Bench/releases).
- Compile and upload the code to the board.
- Power up the board.
- Join the AP WiFi network called "DIYFB". (The password is "123456789").
- Visit http://diyfb.local in your browser or the IP address shown in the serial monitor on boot.
- You will be presented with a screen that tells you that you need to upload the web-servers index.html and pins.json files
- Browse to the index.html file in the ESP32/DIY-Flow-Bench/data/ folder of the repo you downloaded and upload it.
- Browse to the pins.json file in the ESP32/DIY-Flow-Bench/pins/ folder of the repo you downloaded and upload the file for your MCU.
- Reset the board.
- Refresh your browser.
- You can now access the DIYFB app.
- If you want the DIYFB to join your local WiFi network you can edit the SSID and WiFi password details on the configuration screen.


