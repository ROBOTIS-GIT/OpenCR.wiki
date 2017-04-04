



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



## Bootloader writing
The STM32F7xx, which is used for the main MCU on the OpenCR board, supports DFU(Device Firmware Upgrade). This enables the built-in bootloader of the MCU by itself to boot the DFU protocol by using USB, primarily for the bootloader initialization, the recovery mode, and the bootloader update. The biggest advantage to let the users be able to use bootloader with USB but no other JTAG equipment. Write the firmware by using the DFU mode which is embedded in MCU without writing / debugging equipment, such as STLink.

### Programmer Setting

Select Tools → DFU-UTIL

![](http://turtlebot3.readthedocs.io/en/latest/_images/ide7.png)


### Run DFU mode.
Press the Reset button while the Boot button is being pushed. This activates the DFU mode.

![](http://turtlebot3.readthedocs.io/en/latest/_images/ide8.png)

### Download the bootloader.

Click Tools → Burn Bootloader to download the bootloader.

![](http://turtlebot3.readthedocs.io/en/latest/_images/ide9.png)


## Firmware Recovery mode 

If the wrong firmware is downloaded and the board freezes or does not work, you must force the boot loader to run and download the normal firmware.

To execute the boot loader, hold down PUSH SW2 on the board and press the reset button to execute the boot loader. When the boot loader is running, the STATUS LED blinks every 100ms.

You can download the normal firmware while the boot loader is running.

