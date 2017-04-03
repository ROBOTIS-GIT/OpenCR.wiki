



## Install Virtual COM Port Driver
To use OpenCR's USB port as a serial port in Windows, you need a USB CDC driver. You can install the USB driver provided by ST.

[http://www.st.com/en/development-tools/stsw-stm32102.html](http://www.st.com/en/development-tools/stsw-stm32102.html)





## Install the Arduino IDE

Download the latest version of Arduino IDE from the official arduino homepage, and install it. Currently, the OpenCR will be on service in the version 1.16.0 or later.

[https://www.arduino.cc/en/Main/Software](https://www.arduino.cc/en/Main/Software)

The Arduino IDE for Windows is available as an installation version and a compressed version, so you can install it using your preferred method.


## Porting the OpenCR board to the Arduino IDE

### Preferences
After Arduino IDE is run, click File → Preferences in the top menu of the IDE. When the Preferences window appears, copy and paste following link to the Additional Boards Manager URLs textbox. (This step may take about 20 min.)
```
https://raw.githubusercontent.com/ROBOTIS-GIT/OpenCR/master/arduino/opencr_release/package_opencr_index.json
```
![](http://turtlebot3.readthedocs.io/en/latest/_images/ide1.png)


### Install the OpenCR package via Boards Manager
Click Tools → Board → Boards Manager.
![](http://turtlebot3.readthedocs.io/en/latest/_images/ide2.png)

Type OpenCR into the textbox to find the OpenCR by ROBOTIS package. After it finds out, click Install.
![](http://turtlebot3.readthedocs.io/en/latest/_images/ide3.png)

After the installation, “INSTALLED” will be appeared.
![](http://turtlebot3.readthedocs.io/en/latest/_images/ide4.png)

See if OpenCR Board is now on the list of Tools → Board. Click this to import the OpenCR Board source.
![](http://turtlebot3.readthedocs.io/en/latest/_images/ide5.png)

### Port setting
This step shows the port setting for the program uploads. The OpenCR should be connected to the PC and the OpenCR via the USB ports.

Select Tools → Port → COM1.
```
The value of COM1 may be different depending on the environment connected to the PC.
```





# Update Bootloader in Windows


## Install WinUSB Driver
To install the boot loader on Windows using OpenCR's DFU mode, you need to install WinUSB driver.
The driver installation is done using the zadig program and is downloaded from the link below.

[http://zadig.akeo.ie/](http://zadig.akeo.ie/)


Run the zadig and select the List All Devices option so you can see all your USB devices.
![](https://github.com/ROBOTIS-GIT/ROBOTIS-Documents/blob/master/wiki-images/OpenCR/dfu_1.png?raw=true)


Change the OpenCR board to DFU mode, select STM32 BOOTLOADER, and install it with the WinUSB driver.
![https://github.com/ROBOTIS-GIT/ROBOTIS-Documents/blob/master/wiki-images/OpenCR/dfu_2.png?raw=true](https://github.com/ROBOTIS-GIT/ROBOTIS-Documents/blob/master/wiki-images/OpenCR/dfu_2.png?raw=true)



## Writting bootloader 

 - [Writting bootloader in Arduino IDE](https://github.com/ROBOTIS-GIT/OpenCR/wiki/Arduino_Setup_Linux#bootloader-writing)
