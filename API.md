## API Overview

The controller can be interrogated via a simple serial API. All functions that are available in the WebUI are also accessible via the API using a simple state interrogation > response protocol.

You can access these responses by simply sending the appropriate character via the Serial Monitor in the Arduino IDE. Make sure that you don't send additional line endings (CR/LF).

The full command list is included below. There are also some additional debug functions that are only available to the API.

Using the serial monitor when initially putting your project together makes project testing much easier than having to use the WebUI

The API can easily be interrogated by third party applications. 

From V1 Beta Release #16 CRC checksum data is appended to the end of the API response to allow for data validation. 

NOTE: CRC is temporarily disabled on V2.0


## API Command List

API functions are accessed using the following commands. NOTE: API commends are case sensitive!


```
 DIYFB API Commands
  ==============================
  API Response Format
  Command : Value : Checksum
  ==============================
  3 : 3.3V Voltage Value
  5 : 5V Voltage Value
  B : Barometric Pressure
  C : JSON Configuration Data
  D : MAF data max value
  d : MAF data key max value
  E : Enum1
  e : Enum2
  F : Flow Value in CFM
  f : Flow Value in KG/H
  H : Humidity Value
  I : IP Address
  J : JSON Status Data
  L : Leak Test Calibration
  l : Leak Test
  M : MAF RAW Value
  m : MAF Voltage
  N : Hostname
  O : Flow Offset Calibration
  R : Reference Pressure Value
  r : Reference Pressure Voltage
  S : WiFi SSID
  T : Temperature in Celcius
  t : Temperature in Fahrenheit
  U : Uptime in hhhh.mm
  V : Version
  X : xTask memory usage   
  ? : Help
  ~ : Restart ESP
  $ : Reset WiFi
  @ : Stream Status
  ! : Debug Mode
  < : Last Error
  ==============================
```


NOTE: The above key can be viewed in the serial monitor by sending a '?' character



## API Response Format

The API response is standardised to allow easy decoding by third party applications. The response can be validated by both the response code and the checksum appended to the end of the response. The checksum can be disabled in the configuration settings.

The data portion of the response is delimited by the colon character (':') to allow the data to be more easily extracted using standard string manipulation functions. This technique also allows for variable data lengths and floating point responses to be used.



### Example API request 

API Request for software version ('V')


API Response  'V:1.1.20080705: 36095'


### Response anatomy

The response comprises of two elements. The message data and the checksum


    V:1.1.20080705:   36095

    |-------------|   |---|  
     Message Data      CRC

The message data can be further broken down as follows:  'V' + ':' + '1.1.20080705' + ':'

Where:

* Response Code:  'V'
* Delimiter:      ':' 
* Data:           '1.1.20080705'
* Delimiter:      ':' 

NOTE: The delimiter character can be set in the configuration file.

<!--

## Checksum calculation



The checksum is calculated using a simple CRC function based on the built-in CRC functions of the AVR LIBC, which is the main library of the Arduino software. It is calculated from the message data.

The checksum function is shown below

    uint16_t calcCRC(char* str) {
        // Initialise CRC
        uint16_t CRC = 0; 
        // Traverse each character in the string
        for (int i=0;i<strlen(str);i++) {
            // update the CRC value using the built in _crc16_update function
            CRC= _crc16_update (CRC, str[i]); 
        }
        return CRC;
    }

The checksum is then appended to the end of the message data. 

A typical message data using the example above would comprise of 'V:1.1.20080705:' 

The checksum is calculated and added using the code below:

    // Append delimiter to message data
    messageData += API_DELIM ;

    // Convert message data to char array for CRC function
    messageData.toCharArray(serialResponse, sizeof(serialResponse));

    // Send API Response
    Serial.print(messageData + calcCRC(serialResponse) + "\r\n");

The checksum is then appended to the message data and sent to the serial port which results in a response similar to the example we used above

    V:1.1.20080705:36095

### Checksum Validation

After receiving an API response, to validate the checksum it first needs to be split from the end of the response and stored for later comparison. 

Using the example we used above:

    V:1.1.20080705:   36095

    |-------------|   |---|  
     Message Data      CRC

The message data portion of the response can then be used to create a new checksum using the function listed above. 

    newCRC = calcCRC(messageData);

The new checksum can then be compared to the stored checksum to validate that the data received has not changed or become corrupted.

It is worth noting that as the CRC functions in the AVR LIBC are written in optimised assembler, you may need to use different code for other platforms to calculate the same value. This would be the equivalent function in C to calculate the CRC:


    uint16_t crc16_update(uint16_t crc, uint8_t a)
    {
    int i;
    crc ^= a;
    for (i = 0; i < 8; ++i)
    {
        if (crc & 1)
        crc = (crc >> 1) ^ 0xA001;
        else
        crc = (crc >> 1);
    }
    return crc;
    }

-->