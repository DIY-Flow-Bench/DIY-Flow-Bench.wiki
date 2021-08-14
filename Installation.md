## Installing the code

The code is designed to run on an Arduino MEGA 2560 and out of the box will work with the following setup

- Arduino Mega 2560
- DIY-Flow-Bench shield (future release)

The code will run without a display and can be operated via a simple serial API using the Arduino serial monitor.

You can also use a basic LCD keypad shield or alternately other display units supported by the tcmenu library. 

You can also modify the pin designations to work with other hardware, there is more about this in the configuration and customisations sections of the WIKI

To use the code, download the latest release from the releases page and then unpack into your local Arduino project folder or where ever you like to manage your Arduino project files. The default Arduino project folder can usually found at the following location

`Documents/Arduino/`


## Dependencies
The program has a number of dependencies / libraries that must be available for it to work. 

Unfortunately support for automatically managing libraries within projects does not exist on the Arduino platform and so it is something that has to be done manually.

The required libraries are provided in the 'libraries' folder of the distribution for your convenience

`/libraries/tcMenu`

`/libraries/IoAbstraction`

`/libraries/liquidCrystalIO`

The following optional libraries may also be required based on the components that you use

`/libraries/Sparkfun_BME280`

If you get compile errors, then it is possible that one or more of these libraries are missing from your Arduino IDE, this is most likely if you have never used these libraries before in other projects. 

Check your compile error messages to get an understanding of why the compile failed. To view these messages turn on verbose reporting in the Arduino IDE settings for 'compile' and 'upload'.

If you do have missing dependencies, the fix is simple. All you need to do is copy the missing libraries into a location that the arduino IDE can find them. You have a couple of options for this...

You can install the libraries via the Tools > Manage Libraries function in the Arduino IDE.

If the library is not available within the IDE then you ay need to install it manually. The simplest way is to copy the libraries into the 'src' folder within the project. The 'src' folder is a special kind of folder that the Arduino IDE will search recursively inside for .cpp and .h files, making it a good place to put dependencies that your code needs. This is also a good solution if you have multiple Arduino projects that depend on different versions of the same library as it isolates the libraries from other projects.

You can also copy the library files into your Arduino libraries folder. This can normally be found in /Documents/Arduino/libraries The caveat here is that these libraries will be available to your other Arduino projects. This can be a good or bad thing: Good for convenience but bad if you have multiple libraries that have the same name as this will give you errors at compile time. For this reason it is better to start off trying to compile the code without any libraries added and then only add those that it cannot find.

In addition to the above libraries, the following standard libraries may be required and are available for installation within the Arduino IDE itself: (tools > manage libraries).

`arduino-NVM`

`liquidCrystalIO`

## Windows 10 Adding Libraries from the DIY-Flow-Bench
 
1.	Download the latest release from the releases page and then unpack into your local Arduino project folder or where ever you like to manage your Arduino project files. 
2.	Open up your Arduino folder using file explorer It should be in 
C: \Documents\Arduino\libraries (The default Arduino project folder can usually found at this following location)
3.	Open up the unzipped latest release DIY-Flow-Bench using file explorer and open the libraries sub folder to show the 4 library’s in a new window
4.	Drag and drop each of the library folders from unzipped DIY-Flow-Bench\libraries to the C: \Documents\Arduino\libraries (The default Arduino project folder can usually found at this following location)
5.	Now open up Arduino IDE and check that the libraries re added


# ESP32 Port

At present the ESP32 development branch is not officially supported, but if you want to download and install the code, the following instructions should help you get up and running

The ESP32 port is developed under the Arduino Editor. But to get the Arduino Editor to recognise the ESP32 board you need to install some additional libraries.

Essentially there's three parts to installing the ESP32 firmware.

- Setting up the Arduino Editor to recognise the board + handle SPIFFS transfer (SPIFFS - Serial Peripheral Interface Flash File System)
- Compiling and uploading the firmware
- Transferring the webserver files to the SPIFFS Partition

### Setting up the Arduino editor

I'm going to cheat here and send you to another website as the methods to set up the Arduino Editor are well covered and whilst I will eventually update the Wiki with more ESP32 specific instructions, at the moment I'm tied up with programming.

You need to set up the editor...

https://randomnerdtutorials.com/installing-the-esp32-board-in-arduino-ide-windows-instructions/

And set up SPIFFS...

[https://randomnerdtutorials.com/install-esp32-filesystem-uploader-arduino-ide/](https://randomnerdtutorials.com/install-esp32-filesystem-uploader-arduino-ide/)

### Compiling and uploading the firmware

Take a look in the configuration.h file for the Wifi settings. Change the settings for your own Wifi SSID / Password.

In the Arduino Editor go to Tools > Boards > ESP32 and select the 'ESP32 Dev Module'

Next you need to set up the partitions, go to Tools > Partition Scheme and select 'No OTA 2MB APP / 2MB SPIFFS' this will allocate 2mb to application storage and 2mb for the SPIFFS partition

Now you can compile and upload the firmware.

### Transferring Files to the SPIFFS Partition

The partitions you created above allocates a dedicated mount point for file storage. This houses files like the webserver files. Unfortunately these files are not uploaded when the firmware is uploaded and so must be transferred manually. Out of the box there is no direct access to the SPIFFS partition, so you need to use a third party uploader.

There's a number of ways to do this, but the method outlined previously uses the Arduino editor and so should be manageable for most people.

[https://randomnerdtutorials.com/install-esp32-filesystem-uploader-arduino-ide/](https://randomnerdtutorials.com/install-esp32-filesystem-uploader-arduino-ide/)

If you want to look at other methods you can also use platformio CLI to transfer the files using the terminal (CMD prompt)

### Running the app

Once the firmware and webserver files have been uploaded to the board it should automatically connect to your local WiFi network using the credentials you saved in the configuration file. To see what the IP address of the board is, open up the serial monitor in the Arduino IDE and reset the board. It will report whether the device has successfully connected to the WiFi network and echo the IP address.

You can also access the IP address and SSID via the API using the following API calls

```
I : Report IP Address
S : Report IP SSID
```

To access the Flow Bench simply put the IP address into your browser like this...

http://192.168.1.76 

(your IP address will no doubt be different)

### Support

Please bear in mind that whilst this branch is still in development there is no official support offered for the ESP32 version. With that said, if you do need assistance or have found a bug or issue, please feel free to create a discussion in the forum, raise a bug report or post on the Discord channel.