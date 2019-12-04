## Menu System

The project is built pre-configured to use an Arduino Mega 2560 and a standard 4x20 LCD display connected via I2C bus, along with a click wheel encoder as an input device. The display, input device and menu system are all handled by the tcMenu library.

If you want to change the configuration to utilise a different display or input device, then you can use the tcMenu Designer application to generate a different tcMenu library. No other code changes are required.

To generate a new tcMenu configuration, first you must download the tcMenu application from the tcMenu GIThub page

https://github.com/davetcc/tcMenu/releases

1. Copy the DIY-Flow-Bench project to your local computer.
2. Open the tcMenu Designer application.
3. Open the DIY-Flow-Bench project file which you can find in the root of the DIY-Flow-Bench project (menu.emf).
4. From the tcMenu Designer applications 'Code' menu, select 'Generate Code'. This will open up a dialog.
5. In the Code Generator dialog you can select the platform, input type and display type.
6. You can also change the pins and parameters in the lower portion of the dialog.
7. When you are happy, click on the 'Generate Code' button.

The application will re-generate the following files:

DIY-Flow-Bench_menu.h
DIY-Flow-Bench_menu.cpp

It will also add any library files needed


