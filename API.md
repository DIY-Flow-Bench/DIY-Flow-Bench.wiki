## API Overview

From V1 Beta Release #9 the controller can be interrogated via simple serial API. All functions that are available in the LCD menu are also accessible via the API using a simple state interrogation > response protocol.

You can access these responses by simply sending the appropriate character via the Serial Monitor in the Arduino IDE. Make sure that you don't send additional line endings (CR/LF).

The full command list is included below. There are also some additional debug functions that are only available to the API.

Using the serial monitor when initially putting your project together makes project testing much easier than navigating the screen to test sensors.

The API can easily be interrogated by third party applications. From V1 Beta Release #16 CRC checksum data is appended to the end of the API response to allow for data validation. 

NOTE: CRC is temporarily disabled on ESP32


## API Command List

API functions are accessed using the following commands. NOTE: API commends are case sensitive!


### General Commmands

'V' - Return firmware version

'F' - Return flow value in cfm

'T' - Return temperature value in deg C

'H' - Return humidity value in RH

'R' - Return reference pressure value in in/h2o

'B' - Return barometric Pressure in KPa

'E' - Return Enum comprising of - Flow:Ref:Temp:Humidity:Baro

'I' - Return IP Address

'S' - Return WiFi / AP SSID

'N' - Return Hostname

'J' - Return JSON Formatted status



### Debug Commands


'!' - Debug Mode (Enables Verbose messaging)

'M' - Return MAF Data (NOTE: will only return data if flow > 0)

'D' - Debug MAF on

'd' - Debug MAF off

'v' - System voltage

'm' - Return MAF sensor voltage

'b' - Return Baro sensor voltage

'r' - Return reference pressure sensor voltage

'h' - Return humidity sensor voltage

't' - Return temperature sensor voltage


### Calibration commands

'L' - Perform Leak test calibration [+return ok/nok]

'l' - Perform leak test [+return ok/nok]

'O' - Perform offset calibration [+return ok/nok]


NOTE: not all commands available in V1 Beta Release #9. Additional commands available from Build 20080201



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

