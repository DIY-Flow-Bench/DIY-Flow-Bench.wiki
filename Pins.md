I/O configuration can be set on the pins page of the GUI. This allows custom I/O configuration and non-standard ESP32 boards to be used. Pins can be set by manually typing the value into the input box or by using the +/- buttons.

Setting the value to '-1' will disable the function.

<img width="1221" alt="Screenshot 2025-01-16 at 11 11 58 pm" src="https://github.com/user-attachments/assets/fa53bf64-e9d1-4ab0-b92f-47ba94d8a602" />


It should be noted that the ESP32 has some I/O pins that have reserved functions and setting these reserved pins to some I/O types can result in system errors. If you suspect that you have incorrectly set a pin and your ESP32 is unresponsive or slow. You can check the serial monitor to see whether this has caused a kernel panic or other fault.

To reset the Pin configuration you can issue the following command via the serial API in the serial monitor

```
& : Reset Pins
```

To view a full list of API commands you can use the following command

```
? : View help
```

If you are unable to recover the pins settings using the reset command you may need to clear the flash. Please note however that this will remove ALL configuration settings.
