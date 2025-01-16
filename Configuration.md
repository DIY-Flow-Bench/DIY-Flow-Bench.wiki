## Configuring your flow bench

The flow bench configuration can be viewed and modified by visiting the hardware configuration page which can be accessed by following the 'Hardware' link in the navigation bar of the GUI

<img width="1225" alt="Screenshot 2025-01-16 at 5 01 14 pm" src="https://github.com/user-attachments/assets/ea429467-eee2-4ec1-9961-b285a11b6f39" />

The Configuration is split up into a number of 'tiles', each of which contains data relating to a specific functional aspect of the hardware. Each one of these tiles is described below

### System Settings

This section includes various settings related to the system configuration 

- SD Card : Enable or disable
- Minimum Pressure Percent : TBD
- Pipe Radius (ft)

### Power Settings

This section contains settings related to the 3.3v and 5v power supply busses

- Fixed 3.3V Value : Enabling this means that the code uses a fixed 3.3v reference value. Note that this value may differ from the actual supply reference obtained via the 3.3V Reference Pin. 
- 3.3V Trim : This value is used to trim the reference value obtained from the 3.3v reference pin. This value should be set based on the actual 3.3v reference value measured on the PCB. For example if the 3.3v Reference value shown on the mimic page is 3.4v. The 3.3V Trim value should be set to -1.
- Fixed 5V Value : Enabling this means that the code uses a fixed 5v reference value. Note that this value may differ from the actual supply reference obtained via the 3.3V Reference Pin. 
- 5V Trim : This value is used to trim the reference value obtained from the 3.3v reference pin. This value should be set based on the actual 5v reference value measured on the PCB. For example if the 3.3v Reference value shown on the mimic page is 5.1v. The 5V Trim value should be set to -1.

### BME Settings

This section contains settings related to the BME sensor.

- BME Type:
- BME Address:




To configure your flow bench for other sensor configurations you will need to change the settings in the configuration file. This sets up the system hardware and determines what kind of sensors and hardware you are using.

The configuration.json file is shown below. The settings should be fairly explanatory. 

NOTE: It should be noted that json files cannot contain comments. Adding comments will break the system.

## Configuring sensors

You will need to change the sensor settings to suit the hardware setup that you are using. The sensor selection is by number, The decode for these numbers is shown in the relevant sections below.

## MAF Sensor

The MAF sensor settings are contained within the maf.json file which is covered within the [MAF](https://github.com/DeeEmm/DIY-Flow-Bench/wiki/MAF-Data-Files) section of the wiki, however there are still some hardware related MAF settings that can be configured within the configuration.json file.

```
"MAF_SRC_TYPE" : 11,
"MAF_MV_TRIMPOT" : 0.0,
"MAF_ADC_CHANNEL" : 0,
```

Valid settings for the MAF_SRC_TYPE are: 
- 1 (SENSOR_DISABLED)
- 10 (ADS1015)
- **11 (ADS1115)**
- 12 (LINEAR_ANALOG)

The recommended (default) value is 11 (ADS1115)

## Environmental Sensors

The environmental sensors (temp, baro and humidity) are set up as follows:

```
"TEMP_SENSOR_TYPE" : 7,
"FIXED_TEMP_VALUE" : 21,
"TEMP_ANALOG_SCALE" : 1.0,
"TEMP_MV_TRIMPOT" : 0.0,
"TEMP_FINE_ADJUST" : 0.0,
```

Valid values for sensor type are: 
- 1 (SENSOR_DISABLED)
- 3 (FIXED_VALUE)
- **7 (BME_280)**
- 17 (BME_680)
- 12 (LINEAR_ANALOG)

The recommended (default) value is 7 (BME_280)

## configuration.json


```
{
    "SD_CARD_IS_ENABLED" : false,
    "MIN_TEST_PRESSURE_PERCENTAGE" : 80,
    "PIPE_RADIUS_IN_FEET" : 0.328084,
    
    "VCC_3V3_TRIMPOT" : 0.0,
    "VCC_5V_TRIMPOT" : 0.0,
    "USE_FIXED_3_3V_VALUE" : true,
    "USE_FIXED_5V_VALUE" : true,
    
    "BME280_IS_ENABLED" : true,
    "BME280_I2C_ADDR" : 118,
    "BME280_SCAN_DELAY_MS" :  1000,
    
    "BME680_IS_ENABLED" : true,
    "BME680_I2C_ADDR" : 118,
    "BME680_SCAN_DELAY_MS" :  1000,
    
    "ADC_TYPE": 11,
    "ADC_I2C_ADDR" : 72, 
    "ADC_SCAN_DELAY_MS" : 250,
    "ADC_MAX_RETRIES" : 10,
    "ADC_RANGE" : 32767,
    "ADC_GAIN" : 6.144,
    
    "MAF_SRC_TYPE" : 11,
    "MAF_MV_TRIMPOT" : 0.0,
    "MAF_ADC_CHANNEL" : 0,
    
    "PREF_SENSOR_TYPE" : 4,
    "PREF_SRC_TYPE" : 11,
    "FIXED_REF_PRESS_VALUE" : 1,
    "PREF_MV_TRIMPOT" :  0.0,
    "PREF_ANALOG_SCALE" :  1.0,
    "PREF_ADC_CHANNEL" : 1,
    
    "PDIFF_SENSOR_TYPE" : 4, 
    "PDIFF_SRC_TYPE" : 11,
    "FIXED_DIFF_PRESS_VALUE" : 1,
    "PDIFF_MV_TRIMPOT" : 0.0,
    "PDIFF_ANALOG_SCALE" : 1.0,
    "PDIFF_ADC_CHANNEL" : 2,
    
    "PITOT_SENSOR_TYPE" : 4,
    "PITOT_SRC_TYPE" : 11,
    "PITOT_MV_TRIMPOT" : 0.0,
    "PITOT_ANALOG_SCALE" : 1.0,
    "PITOT_ADC_CHANNEL" : 3,
    
    "BARO_SENSOR_TYPE" : 7,
    "FIXED_BARO_VALUE" : 101.3529,
    "BARO_ANALOG_SCALE" : 1.0,
    "BARO_MV_TRIMPOT" : 0.0,
    "BARO_FINE_ADJUST" : 0.0,
    "SEALEVELPRESSURE_HPA" : 1016.90,
    "startupBaroScalingFactor" : 1,
    "startupBaroScalingOffset" : 100,
    
    "TEMP_SENSOR_TYPE" : 7,
    "FIXED_TEMP_VALUE" : 21,
    "TEMP_ANALOG_SCALE" : 1.0,
    "TEMP_MV_TRIMPOT" : 0.0,
    "TEMP_FINE_ADJUST" : 0.0,
    
    "RELH_SENSOR_TYPE" : 7,
    "FIXED_RELH_VALUE" : 36,
    "RELH_ANALOG_SCALE" : 1.0,
    "RELH_MV_TRIMPOT" : 0.0,
    "RELH_FINE_ADJUST" : 0.0,
    
    "SWIRL_IS_ENABLED" :false
}
```



## system.h

In addition to the configuration.json file, there are also some additional settings contained within the system.h file, however these settings are only available at compile time. For most use cases it should not be necessary to edit these settings, but if you have a fringe use-case, such as running a headless system, then you can change those settings in system.h and recompile.

```
#pragma once
#include <string>
using namespace std;




/***********************************************************
* CONFIGURE FILESYSTEM
***/

#define FORMAT_FILESYSTEM_IF_FAILED


/***********************************************************
* CONFIGURE COMMS
*
* Default comms port is 0 (U0UXD) - (USB programming port) This is used for API / Status Messages / Debugging
* Port 2 (U2UXD) is used to communicate with digital gauge for automated measurements & logging
*
***/

#define SERIAL0_ENABLED                                     // Default serial comms (API & status)
// #define SERIAL2_ENABLED                                  // Digital guage serial protocol

#define SERIAL0_BAUD 115200
#define SERIAL2_BAUD 9600
// #define MAC_ADDRESS {0x32, 0xAE, 0xA4, 0x07, 0x0D, 0x00}    // MAC Address (uncomment to enable)
// #define STATIC_IP {192,168,1,222}                           // Static IP address (uncomment to enable)
#define SUBNET {192,168,1,1}                                // Subnet (For static IP)
#define GATEWAY {255,255,0,0}                               // Default gateway (For static IP)
#define WEBSERVER_ENABLED                                   // Disable to run headless


/***********************************************************
 * SYSTEM SETTINGS
 * NOTE: Some of these settings may break operation. Change with care.
 ***/
#define BOOT_MESSAGE "May the flow be with you..."
#define PAGE_TITLE "DIY Flow Bench"
#define SHOW_ALARMS true
#define MIN_REFRESH_RATE 250
#define API_IS_ENABLED                                  
#define API_BLOB_LENGTH 1024
#define API_RESPONSE_LENGTH 64
#define API_STATUS_LENGTH 128
#define API_JSON_LENGTH 1020
#define API_SCAN_DELAY_MS 250
#define PRINT_BUFFER_LENGTH 128
// #define API_CHECKSUM_IS_ENABLED                       
#define FILESYSTEM SPIFFS
#define SENSOR_TASK_MEM_STACK 2400 // 2200
#define ENVIRO_TASK_MEM_STACK 2000 // 1800
#define DATA_JSON_SIZE 1500
#define SETTINGS_JSON_SIZE 1700 //1200 
#define LANGUAGE_JSON_SIZE 1200
#define CONFIG_JSON_SIZE 1700 //1536 //1200 
#define CAL_DATA_JSON_SIZE 128
#define LIFT_DATA_JSON_SIZE 384
#define MAF_JSON_SIZE 3000
#define VTASK_DELAY_ADC 500
#define VTASK_DELAY_BME 500
#define VTASK_DELAY_SSE 500


/***********************************************************
* WEBUI SETTINGS
***/
#define STATUS_UPDATE_RATE 500                              // time between SSE push in milliseconds

#define GUI_COLOUR_UNSET "pink"
#define GUI_COLOUR_SET "#44b112"
#define GUI_COLOUR_ERROR "red"

```


