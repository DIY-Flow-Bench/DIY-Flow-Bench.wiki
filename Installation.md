The ESP32 code is developed within the Arduino Editor. But to get the Arduino Editor to recognise the ESP32 board you need to install some additional libraries.

Essentially there's three parts to installing the ESP32 firmware.

- Setting up the Arduino Editor to recognise the board
- Compiling and uploading the firmware
- Transferring the webserver files to the board

## Setting up the Arduino editor

I'm going to cheat here and send you to another website as the methods to set up the Arduino Editor are well covered and whilst I will eventually update the Wiki with more ESP32 specific instructions, at the moment I'm tied up with programming.

You need to set up the editor...

https://randomnerdtutorials.com/installing-the-esp32-board-in-arduino-ide-windows-instructions/

## Dependencies

The following dependencies are used in the project and should be installed via the library manager.

- **Wire.h** [https://github.com/espressif/arduino-esp32/blob/master/libraries/Wire/src/Wire.h](https://github.com/espressif/arduino-esp32/blob/master/libraries/Wire/src/Wire.h) (Wire is part of the arduino-esp32 Library)
- **WiFi.h** [https://github.com/espressif/arduino-esp32](https://github.com/espressif/arduino-esp32) (WiFi is part of the arduino-esp32 Library)
- **AsyncTCP.h** [https://github.com/me-no-dev/AsyncTCP](https://github.com/me-no-dev/AsyncTCP)
- **ESPAsyncWebServer.h** [https://github.com/me-no-dev/ESPAsyncWebServer](https://github.com/me-no-dev/ESPAsyncWebServer)
- **SPIFFS.h** [https://github.com/espressif/arduino-esp32](https://github.com/espressif/arduino-esp32) (SPIFFS is part of the arduino-esp32 Library)
- **ArduinoJson.h**  [https://arduinojson.org/](https://arduinojson.org/) (Note V6 used)
- **ESPmDNS.h** [https://github.com/espressif/arduino-esp32](https://github.com/espressif/arduino-esp32) (ESPmDNS is part of the arduino-esp32 Library)
- **Adafruit_ADS1X15.h** [https://github.com/adafruit/Adafruit_ADS1X15](https://github.com/adafruit/Adafruit_ADS1X15)

Depending on the hardware you use, the following additional libraries may also be required

- **Adafruit_Sensor.h** [https://github.com/adafruit/Adafruit_Sensor](https://github.com/adafruit/Adafruit_Sensor) Also known as the 'Adafruit Unified Sensor' library
- **Adafruit_BME280.h** [https://github.com/adafruit/Adafruit_BME280_Library](https://github.com/adafruit/Adafruit_BME280_Library)


## Compiling and uploading the firmware

In the Arduino Editor go to Tools > Boards > ESP32 and select the 'ESP32 Dev Module'

Next you need to set up the partitions, go to Tools > Partition Scheme and select 'No OTA 2MB APP / 2MB SPIFFS' this will allocate 2mb to application storage and 2mb for the SPIFFS partition

Now you can compile and upload the firmware.

## Running the app

The first time you run the app it will create a WiFi access-point called DIYFB. Connect to this Wifi Network using the following password

```
123456789
```

Once connected you should be able to type the following address into your browser

[http://diyfb.local](http://diyfb.local)

If your computer does not support Multicast DNS (mDNS) you may have to access the application using its IP address. To find the IP address, open up the serial monitor and reboot the board. It will report system info including the IP address in the serial monitor.

You should then be able to access the application. When accessing the application for the first time it does not have a Web-UI file, you will need to upload the index.html.gz page manually. This can be found in the data folder. The application provides an upload dialog to do this via the browser.

Once uploaded you can refresh the page to view the application.

Baseline configuration and calibration data is automatically created. Configuration data can be viewed and edited from the configuration tab in the Web-UI. 

NOTE: If the data in the configuration tab looks like capitalised text instead of valid values, then either the config.json file has not been created or is corrupt. Rebooting the ESP32 will force the creation of the config.json and cal.json files if they do not exist.

## Connecting to local WiFi

Once done you have the application running you can edit the 'WiFi SSID' and 'WiFi Password' credentials on the configuration page so that the ESP32 will connect to the nominated WiFi network. Simply edit and and save the data. When you reboot the board it will automatically attempt to connect to your local WiFi network using the credentials supplied. If it does not establish a connection within the time period defined by 'WiFi Timeout' then it will default back to creating a WiFi access point (AP Mode) that can be accessed by using the credentials stored in the 'WiFi AP SSID' and 'WiFi AP Password' Fields.