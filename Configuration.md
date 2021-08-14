## Configuring your flow bench

~~To configure your flow bench you will need to change the configuration settings in the configuration file~~

~~All user editable settings can be found within configuration.h~~

vA brief explanation of each section is included here but detailed comments can also be found within the configuration file itself.~~

All settings can be accessed via the web user interface. Please see the ESP32 section below for details.

The Arduino V1 settings listed below will be removed when the ESP branch is merged into main

***



### Language Settings
_Language file_
* char LANGUAGE_FILE = "EN_Language.h";

***


### General Settings

 _Minimum pressure that we consider the bench is 'operational' / 'running' / vac source is on_
* #define MIN_BENCH_PRESSURE 0    

_Flow rate in cfm below which bench is considered off_
* #define MIN_FLOW_RATE 3                  

_Number of scans over which to average output (helps stabilise results)_
* #define CYCLIC_AVERAGE_BUFFER 5          

_Minimum voltage that we consider the bench is 'operational' / 'running' / vac source is on_
* #define MIN_MAF_MILLIVOLTS 100

_Lowest test pressure bench will generate accurate results._
* #define minTestPressurePercentage 80 

***


### Select Board Type

 _Uncomment / Comment board as required. (Default Board is Mega2560.)_
_Additional boards can be added in boards.h_
* #define ARDUINO_MEGA_2560
* //#define ARDUINO_UNO

***



### Configure Communications
 
_Enable / Disable API_
* #define API_ENABLED                    

_Add checksum to serial API response_
* //#define DISABLE_API_CHECKSUM 

_Delimiter used in API response_
* #define API_DELIM ':'

_Serial0 enabled - Tx / Rx (Pins 1/0 on MEGA + serial monitor)_
* #define SERIAL0_ENABLED                

_Serial0 communication speed_
* #define SERIAL0_BAUD_RATE 9600          // default 9600 

_Serial1 enabled - Tx / Rx (Pins 18/19 on MEGA + serial monitor)_
* #define SERIAL1_ENABLED                 

_Serial1 communication speed_
* #define SERIAL1_BAUD_RATE 9600          // default 9600 

_BME I2C address_
* #define BME280_I2C_ADDR 0x77            // (default 0x77) / Alternate 0x76         

***



### Configure Alarms
 
_Display alarms on screen (overwrites display until acknowledged)_
* #define showAlarms true 

***



### Configure Manometers

_Flow Manometer_
* //#define FLOW_MANOMETER
* #define FLOW_MANOMETER_I2C_ADDR

_Pitot Manometer_
* //#define PITOT_MANOMETER
* #define PITOT_MANOMETER_I2C_ADDR

_Pitot Bar Meter
* //#define PITOT_BARMETER
* #define PITOT_BARMETER_I2C_ADDR
* #define PITOT_BARMETER_INVERT

***



### TC Menu / Display Settings

* #define showRemoteDialogs true   

***


### Configure MAF

_Uncomment to enable_

_Test Data_ 
* #include "mafData/TEST.h"   
  
_GM_LS2 MAF_
* //#include "mafData/GM_LS2.h"     

_PMAS MH95-3000 in 100mm housing_
*//#include "mafData/MH95-3000-100.h"   
    
_Example key > value data file (duplicate this as required)_     
* //#include "mafData/exampleKeyValueData.h"

_Example Analog point data file (duplicate this as required)_  
* //#include "mafData/exampleAnalogData.h" 

_SIEMENS_5WK9605 MAF_
* //#include "mafData/SIEMENS_5WK9605.h"     

_DELPHI_AF10118_
* //#include "mafData/DELPHI_AF10118.h"  

***



### Configure Reference Pressure Sensor

_Uncomment to enable MPXV7007 Sensor_
* // #define REF_MPXV7007 

_Uncomment to enable MPX4250 Sensor_
* // #define REF_MPX4250

***

### Configure Pitot Sensor

_Uncomment to enable MPXV7007DP Sensor_
* //#define PITOT_MPXV7007DP                  

_Uncomment to enable CUSTOM Sensor_
* //#define PITOT_OTHER_TYPE

***

### Configure BARO Sensor

_Uncomment to enable BARO_SPARKFUN_BME280 Sensor_
* //#define BARO_SPARKFUN_BME280

_Uncomment to enable BARO_MPX4115 Sensor_
* //#define BARO_MPX4115 

_Uncomment to enable BARO_ADAFRUIT_BME280 Sensor_
* //#define BARO_ADAFRUIT_BME280              

***


### Configure Temperature Sensor

_Uncomment to enable TEMP_SPARKFUN_BME280 Sensor_
* //#define TEMP_SPARKFUN_BME280

_Uncomment to enable TEMP_ADAFRUIT_BME280 Sensor_
* //#define TEMP_ADAFRUIT_BME280

_Uncomment to enable SIMPLE_TEMP_DHT11 Sensor_
* //#define SIMPLE_TEMP_DHT11 

***


### Configure Humidity Sensor

_Uncomment to enable RELH_SPARKFUN_BME280 Sensor_
* //#define RELH_SPARKFUN_BME280

_Uncomment to enable SIMPLE_RELH_DHT11 Sensor_
* //#define SIMPLE_RELH_DHT11 

_Uncomment to enable RELH_ADAFRUIT_BME280 Sensor_
* //#define RELH_ADAFRUIT_BME280

***



### Leak test settings

_Leak test tolerance in cfm_
* #define leakTestTolerance 2    

***


### Calibration Settings

_ Reference pressure that calibration orifice was measured at (leave at 10" if calibrating with CD)_
* #define calibrationRefPressure 10         

_Flow rate for calibration orifice (NOTE: Standard flow rate is 14.4cfm for a CD @ 10"/wg_)
* #define calibrationFlowRate 14.4       

***

### Advanced Calibration Settings

_Not used at this time_
* #define calibrationPlateHighCFM 100       // Flow rate for large calibration orifice
* #define calibrationPlateMidCFM 50         // Flow rate for med calibration orifice
* #define calibrationPlateLowCFM 10         // Flow rate for small calibration orifice