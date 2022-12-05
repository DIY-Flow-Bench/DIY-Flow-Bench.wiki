## Configuring your flow bench

The standard configuration file is set up for use with the DIY-Flow-Bench shield and recommended default MAF sensor and should work without any modifications.

To configure your flow bench for other sensor configurations or flow bench types you will need to change settings in the configuration file. This sets up the system hardware and determines what kind of flow bench you have along with what kind of sensors you are using.

The configuration.h file is shown below. It includes detailed comments for each option. You may need to tweak these for your hardware.

The remaining settings are set via the web user interface.

***


```
/***********************************************************
* The DIY Flow Bench project
* https://diyflowbench.com
*
* configuration.h - define variables and configure hardware
* 
* Open source flow bench project to measure and display volumetric air flow using an ESP32 / Arduino.
*
***/
#pragma once

#include "constants.h"


// Don't forget to update the changelog & README Versions!!
// TODO: Automate build numbering with git tasks

#define MAJOR_VERSION "V2"
#define MINOR_VERSION "0"
#define BUILD_NUMBER "21092201"
#define RELEASE "V.2.0-RC.2"
#define DEV_BRANCH "https://github.com/DeeEmm/DIY-Flow-Bench/tree/ESP32"


/***********************************************************
* SYSTEM SETTINGS
***/
#define BOOT_MESSAGE "May the flow be with you..."
#define PAGE_TITLE "DIY Flow Bench"
#define showAlarms true
#define MIN_REFRESH_RATE 200
#define LANGUAGE_FILE "language/EN_Language.h"



/***********************************************************
* What style of bench is this?
***/
#define MAF_STYLE_BENCH
//#define ORIFICE_STYLE_BENCH
//#define PITOT_STYLE_BENCH
//#define VENTURI_STYLE_BENCH


/***********************************************************
* What orifices are used?
* 
* TODO: Move into configuration data
*
* {diameter_in_mm, cfm_flow@15"}
***/
// double orificeData [][2] = {
//     {51.85,209.5},
//     {42.38,139.5},
//     {29.98,70.4},
//     {21.16,35.5},
//     {9.92,7.8}
// };



/***********************************************************
* DEFAULT USER SETTINGS
***/
 
#define MIN_TEST_PRESSURE_PERCENTAGE 80                     // Lowest test pressure bench will generate accurate results. Please see note in wiki
#define CONF_API_ENABLED                                    // enable API
#define CONF_DISABLE_API_CHECKSUM                           // Add checksum to serial API response TODO: UPDATE CHECKSUM TO NATIVE ESP32 CRC32



/***********************************************************
* CONFIGURE FILESYSTEM
***/

#define FORMAT_FILESYSTEM_IF_FAILED true




/***********************************************************
* SELECT BOARD TYPE 
*
* Default ESP32DUINO 
***/

#define DIYFB_SHIELD                    
//#define ESP32DUINO



/***********************************************************
* TUNE HARDWARE 
***/

#define SUPPLY_MV_TRIMPOT 333                               // Measure and compare to serial monitor value           



/***********************************************************
* CONFIGURE BME280
***/

// (default 0x76) / Alternate 0x77
// Check report in serial monitor on boot for addresses of I2C devices
#define BME280_I2C_ADDR 0x76            
//#define BME280_I2C_ADDR 0x77            
  
  


/***********************************************************
* CONFIGURE ADC
*
* NOTE: standard shield can use ADS1015 (12 bit) or ADS1115 (16 bit) ADC's
* MAF / PRef / PDiff / Pitot sensors are all connected through the ADC (see below for channel designation)
* NOTE: ADC is used at 5 Volts with an I2C level shifter to allow it to communicate on the 3.3v I2C bus of the ESP32
* This allows for an easy way to run 5v sensors on the 3.3v ESP32
* ADC communication can be found in Hardware->getADCRawData()
***/

// Default is 0x48
// Check report in serial monitor on boot for I2C device addresses
#define ADC_I2C_ADDR 0x48 

#define ADC_TYPE_ADS1015 // 12 bit (3 mV/bit)
// #define ADC_TYPE_ADS1115 // 16 bit (188uV/bit)




/***********************************************************
* CONFIGURE MAF
* Uncomment active MAF
* If you want to modify the code to include additional MAF sensors
* You will need to create your own MAF data file. Use exampleSensor.h as an example
***/
    
// Uncomment One sensor only
#define MAF_SENSOR_FILE "mafData/ACDELCO_92281162.h" 
// #define MAF_SENSOR_FILE "mafData/ACDELCO_19330122.h" 
// #define MAF_SENSOR_FILE "mafData/VDO_AFM_043.h"

// #define MAF_SENSOR_FILE  "MH95_3000_100"                 // PMAS MH95-3000 in 100mm housing              
// #define MAF_SENSOR_FILE  "mafData/SIEMENS_5WK9605"       // Data from Tonys tests
// #define MAF_SENSOR_FILE  "mafData/DELPHI_AF10118"        // kg/hr - Data from efidynotuning.com/maf.htm 

// #define MAF_SENSOR_FILE  "mafData/TEST"                  // Test Data


// Set signal source (Uncomment One line only)
//#define MAF_SRC_PIN
#define MAF_SRC_ADC


#define MAF_MV_TRIMPOT 0.0
#define MAF_ADC_CHANNEL 0


/***********************************************************
* CONFIGURE REFERENCE PRESSURE SENSOR
* If you want to modify the code to include additional reference pressure sensors
* You will need to add your volts to kPa algorithm in the function sensors->getPRef()
*
* Recommended sensor is the MPXV7007DP
***/
#define DEFAULT_REF_PRESS_VALUE 1                           // Fixed pressure value in Pascals

// Set signal source (Uncomment One line only)
//#define PREF_SRC_PIN
#define PREF_SRC_ADC

// Set sensor type (Uncomment One line only)
// #define PREF_SENSOR_NOT_USED
// #define PREF_SENSOR_TYPE_LINEAR_ANALOG 
#define PREF_SENSOR_TYPE_MPXV7007        


#define PREF_MV_TRIMPOT 0
#define PREF_ANALOG_SCALE 1.0                               // Scaling factor used for raw analog value
#define PREF_ADC_CHANNEL 2                                  // TODO: TEMP SWAPPED WITH PDIFF (ERROR ON PCB)





/***********************************************************
* CONFIGURE DIFFERENTIAL PRESSURE SENSOR
* If you want to modify the code to include additional reference pressure sensors
* You will need to add your volts to kPa algorithm in the function sensors->getPDiff()
* 
* Recommended sensor is the MPXV7007DP
***/
#define DEFAULT_DIFF_PRESS_VALUE 1                          // Fixed pressure value in Pascals

// Set signal source (Uncomment One line only)
//#define PDIFF_SRC_PIN
#define PDIFF_SRC_ADC

// Set sensor type (Uncomment One line only)
#define PDIFF_SENSOR_NOT_USED            
// #define PDIFF_SENSOR_TYPE_LINEAR_ANALOG 
// #define PDIFF_SENSOR_TYPE_MPXV7007          

#define PDIFF_MV_TRIMPOT 0
#define PDIFF_ANALOG_SCALE 1.0                               // Scaling factor used for raw analog value
#define PDIFF_ADC_CHANNEL 1                                  // TODO: TEMP SWAPPED WITH PREF (ERROR ON PCB)



/***********************************************************
* CONFIGURE PITOT PRESSURE SENSOR
* If you want to modify the code to include additional pitot pressure sensors
* You will need to add your volts to kPa algorithm in the function sensors->getPitot()
* Note Pitot sensors need to be a differential pressure sensor (DP)
*
* Recommended sensor is the MPXV7007DP
***/

// Set signal source (Uncomment One line only)
//#define PITOT_SRC_PIN
#define PITOT_SRC_ADC



// Set sensor type (Uncomment One line only)
// #define PITOT_SENSOR_NOT_USED
// #define PITOT_SENSOR_TYPE_LINEAR_ANALOG                   // Use analog signal from PITOT_PIN
#define PITOT_SENSOR_TYPE_MPXV7007DP

#define PITOT_MV_TRIMPOT 0.0
#define PITOT_ANALOG_SCALE 1.0                               // Scaling factor used for raw analog value
#define PITOT_ADC_CHANNEL 3


/***********************************************************
* CONFIGURE BARO SENSOR
*
* Default Baro 101.3529kpa - standard sea level baro pressure (14.7 psi) 
*
* Recommended sensor is the BME280
***/


// Uncomment One line only
// #define BARO_SENSOR_TYPE_FIXED_VALUE
// #define BARO_SENSOR_TYPE_LINEAR_ANALOG                   // Use analog signal from REF_BARO_PIN
#define BARO_SENSOR_TYPE_BME280
// #define BARO_SENSOR_TYPE_MPX4115

#define DEFAULT_BARO_VALUE 101.3529
#define BARO_ANALOG_SCALE 1.0                               // Scaling factor used for raw analog value
#define startupBaroScalingFactor 1                          // scaling factor when using reference pressure sensor for baro correction
#define startupBaroScalingOffset 100                        // scaling offset when using reference pressure sensor for baro correction

#define BARO_MV_TRIMPOT 0



/***********************************************************
* CONFIGURE TEMPERATURE SENSOR
*
* Recommended sensor is the BME280
***/
#define DEFAULT_TEMP_VALUE 21                               // Value to return if no sensor used
#define TEMP_ANALOG_SCALE 1.0                               // Scaling factor used for raw analog value

// Uncomment One line only
//#define TEMP_SENSOR_NOT_USED
// #define TEMP_SENSOR_TYPE_FIXED_VALUE
// #define TEMP_SENSOR_TYPE_LINEAR_ANALOG                   // Use analog signal from TEMPERATURE_PIN
#define TEMP_SENSOR_TYPE_BME280
// #define TEMP_SENSOR_TYPE_SIMPLE_TEMP_DHT11

#define TEMP_MV_TRIMPOT 0
#define TEMP_ANALOG_SCALE 1.0                               // Scaling factor used for raw analog value



/***********************************************************
* CONFIGURE HUMIDITY SENSOR
*
* Recommended sensor is the BME280
***/
#define DEFAULT_RELH_VALUE 36                               // Value to return if no sensor used
#define RELH_ANALOG_SCALE 1.0                               // Scaling factor for raw analog value

// Uncomment ONE of the following
//#define RELH_SENSOR_NOT_USED
// #define RELH_SENSOR_TYPE_FIXED_VALUE
// #define RELH_SENSOR_TYPE_LINEAR_ANALOG                   // Use analog signal from HUMIDITY_PIN
#define RELH_SENSOR_TYPE_BME280
// #define RELH_SENSOR_TYPE_SIMPLE_RELH_DHT11

#define RELH_MV_TRIMPOT 0


/***********************************************************
* ADVANCED CALIBRATION SETTINGS
*
* For a more detailed explanation of these settings
*
***/

// NOTE: This method is currently unused
// It is not clear if this method would produce usable results for all sensors.
// Suggest that once project is stable, method is implimented and results compared against known good data to validate 

// generate MAF data table using three point method
#define calibrationPlateHighCFM 100                         // Flow rate for large calibration orifice
#define calibrationPlateMidCFM 50                           // Flow rate for med calibration orifice
#define calibrationPlateLowCFM 10                           // Flow rate for small calibration orifice

```

## Creating custom pin definitions

If you are running your own shield or have created custom hardware then it might be beneficial to create your own custom pin mapping. The benefit of this is that your custom pin mapping will not get overwritten when updating and you can easily copy and paste your entire custom pin mapping into new releases. 

Creating a custom pin mapping is pretty straightforwards. The easiest way to do this is to copy one of the existing pin mappings, these can be found in the file pins.h

The section below shows the pin map for one board, copy the entire section and paste it at the end of the file. Note the setting "BOARD_TYPE" and the opening IFDEF statement '#ifdef ESP32DUINO" you will need to create a unique name for your pin map and change these settings. NOTE that you cannot use spaces or special characters. (You can use the underscore or hyphen characters instead of a space.)


```
/***********************************************************
 * CUSTOM ESP32 / ESP32DUINO BASED SOLUTION
 *
 * NOTE: the ESPDuino has 18 available I/O pins
 * On the Wemos D1R32 board there are also 3 additional I/O pins not on the header - 15/32/33
 *
 * Available GPIO Pins = 2/4/35/34/36/39 | 18/19/23/5/13/12 | 14/27/16/17/25/26 
 * 1/3/21/22 reserved for Serial / I2C Additionally 16/17 reserved for gauge data connection
 * NOTE: GPIO 5, 15, 16, 17, 18, 19, 23 cannot be used for ADC
 * NOTE: 12. 13. 14, 15 may be used for JTAG Debugging provided that normal use is disabled
 ***/
#ifdef ESP32DUINO
    
    #define BOARD_TYPE              "ESP32DUINO"
    
    // Define Physical Pins
    
    // VAC CONTROL
    #define VAC_SPEED_PIN               25                      // Built in DAC1 - used for speed reference for VFD
    #define VAC_BLEED_VALVE_PIN         26                      // Built in DAC2 - used for bleed valve control
    
    #define VAC_BANK_1_PIN              5                       // vac motor(s) on/off
    #define VAC_BANK_2_PIN              13                      // Provision for 2 stage Vac motor control
    #define VAC_BANK_3_PIN              12                      // Provision for 3 stage Vac motor control
    
    //STEPPER MOTOR CONTROLLER
    #define AVO_ENBL_PIN                18                     
    #define AVO_STEP_PIN                19
    #define AVO_DIR_PIN                23
    
    #define VCC_3V3_PIN                 35                      // TODO: Define pin
    #define VCC_5V_PIN                  35                      // 10k-10k divider across 5v across 5v supply
    
    // SENSORS
    #define SPEED_SENSOR_PIN            0                       // turbine speed for turbo flow bench
    
    // NOTE: these inputs are handled by ADC
    #define MAF_PIN                     33                     // NOTE: I2C ADC is used instead
    #define REF_PRESSURE_PIN            33                     // NOTE: I2C ADC is used instead
    #define DIFF_PRESSURE_PIN           33                     // NOTE: I2C ADC is used instead
    #define PITOT_PIN                   33                     // NOTE: I2C ADC is used instead
    
    // NOTE: These inputs are handled by BME280
    #define TEMPERATURE_PIN             33                     // NOTE: I2C BME280 used
    #define REF_BARO_PIN                33                     // NOTE: I2C BME280 used
    #define HUMIDITY_PIN                33                     // NOTE: I2C BME280 used

  
    
    // ORIFICE DETECTION                                                                                    
    #define ORIFICE_BCD_BIT1_PIN        34                      
    #define ORIFICE_BCD_BIT2_PIN        36                      
    #define ORIFICE_BCD_BIT3_PIN        39                      

    // COMMS
    #define SERIAL0_TX_PIN              1                       // API
    #define SERIAL0_RX_PIN              3                       // API
    #define SERIAL2_TX_PIN              16                      // GAUGE PROTOCOL
    #define SERIAL2_RX_PIN              17                      // GAUGE PROTOCOL
    #define SCA_PIN                     21                      // BME280 etc
    #define SCL_PIN                     22                      // BME280 etc
    
    

    // SPARE
    #define SPARE_PIN_1                 14                      
    #define SPARE_PIN_2                 27
    
    // NOTE: Wemos D1R32 also has additional spare I/O points broken out on the board but not in the header (defined below)
    // Preference is NOT to use these in the core code as it ties the project to this specific board (other boards do not have these)
    // These are included here for for users making a custom shield that need additional I/O

    #define SPARE_PIN_3                 15                      // NOTE: Pin 15 cannot be used for ADC (Analog in)
    #define SPARE_PIN_4                 32
    #define SPARE_PIN_5                 33

    
#endif
```

You can then edit the pin numbers to suit your shield / custom solution.

Next, in configuration.h you will need to look for the following section...

```
/***********************************************************
* SELECT BOARD TYPE 
*
* Default DIYFB_SHIELD 
* NOTE: ESP32_WROVER_KIT can be used for debug workflows in VSCode / PlatformIO
* NOTE: If defining new board make sure to add board type definition to Hardware::begin
***/

#define WEMOS_D1_R32 // Using official Shield
// #define ARDUCAM_ESP32S // Using official Shield // TODO Finalise pin mapping (copied from WEMOS_D1_R32 but pins are not correctly mapped yet)
// #define ESP32DUINO // Generic pin mapping for ESP32 UNO style footprint. 
// #define ESP32_WROVER_KIT // DEBUG BUILD ONLY
```

You will note the same setting as in pins.h. In this case "#define ESP32DUINO". You will need to copy this line and change it to the same name you defined in pins.h for your custom configuration. You will also need to make sure that all other #define statements are commented out, so that only your board is loaded.



