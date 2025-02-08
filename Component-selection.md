## Getting the right components

If you want to build your own shield, selection of the components you use to build your bench is the most important aspect of ensuring that your build goes smoothly, or in some cases even works at all. Not all MAF sensors are made equal and not all MAF sensors have published flow characteristic data that you can use to set up your MAF sensor within the code.

For ease of creation we recommend using one of the default sensors as the data for these are already included in the code. The AUSI RS4 sensor (BOSCH_0280218067) is a good choice as it has a maximum flow value of over 800cfm and validated flow data.

If for some reason you cannot use the standard sensors, or just want to use something different, then you will find the following information useful.





## Selecting a Swirl Encoder

The Swirl Encoder is a two channel quadrature encoder. Any voltage compatible (3.3v) encoder should be suitable. It should also be possible to use 5v encoders if the signals are level shifted down to 3.3v. 

![optical_encoder_pair_kit_for_micro_metal_gearmotors](https://user-images.githubusercontent.com/3038710/221814954-0907bdbb-c36b-44e6-aeb4-c66f90413be5.jpg)

Micro optical encoders like those used on micro metal motors are a good option and are available in 3.3v. They are supplied with a trigger wheel and should be easy to mount on a shaft with small bearings in a 3D printed mount.


NOTE: Swirl is reported as a speed value and will be negative when rotating backwards.


## Web UI

The DIYFB system is designed to be used from a tablet or WiFi enabled device with a web browser. It should work with all modern smartphones, tablets and computers. Google Chrome is the recommended browser.

When building your flow bench it is worth considering purchasing a cheap tablet that can be used as the interface. This is the original design intent.


## Advanced API communications

An API interface is available via the serial communications interface. This allows access to all menu functions via Serial communications. For example; the Arduino serial monitor. All menu commands are available to the API. Additionally there are various diagnostic commands available to the API that are not available to the regular WebUI.

The system can easily be used via the serial monitor to send command and receive data. 

For a full listing of all API commands, please refer to the API section

There is also a HTTP based API. However this still needs some work to bring it up to a usable level. 

The HTTP API is designed to be used by third party devices via the ethernet network and provides for bench controls and data to be accessed remotely. For example this could be used by a device such as a RaspberryPi for data logging, or from a remote PC connection to import data directly into Excel.