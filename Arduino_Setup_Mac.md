## Contents

 - [Install the Arduino IDE](#install-the-arduino-ide)
 - [Run the Arduino IDE](#run-the-arduino-ide)
 - [Porting the OpenCR board to the Arduino IDE](#porting-the-opencr-board-to-the-arduino-ide)
 - [Install the OpenCR package via Boards Manager](#install-the-opencr-package-via-boards-manager)
 - [Modemmanager removal](#modemmanager-removal)
 - [Bootloader writing](#bootloader-writing)

***




## Install the Arduino IDE

Download the latest version of Arduino IDE from the official arduino homepage, and install it. Currently, the OpenCR will be on service in the version 1.16.0 or later.

[https://www.arduino.cc/en/Main/Software](https://www.arduino.cc/en/Main/Software)


## Run the Arduino IDE

To run the Arduino IDE on Mac platform, click the Arduino IDE icon as follows.

![](https://github.com/ROBOTIS-GIT/ROBOTIS-Documents/blob/master/wiki-images/OpenCR/arduino_mac_01.png?raw=true)

![](https://github.com/ROBOTIS-GIT/ROBOTIS-Documents/blob/master/wiki-images/OpenCR/arduino_mac_02.png?raw=true)


## Porting the OpenCR board to the Arduino IDE

### Preferences
After Arduino IDE is run, click File → Preferences in the top menu of the IDE. When the Preferences window appears, copy and paste following link to the Additional Boards Manager URLs textbox. (This step may take about 20 min.)
```
https://raw.githubusercontent.com/ROBOTIS-GIT/OpenCR/master/arduino/opencr_release/package_opencr_index.json
```
![](https://github.com/ROBOTIS-GIT/ROBOTIS-Documents/blob/master/wiki-images/OpenCR/arduino_mac_03.png?raw=true)


### Install the OpenCR package via Boards Manager
Click Tools → Board → Boards Manager.
![](https://github.com/ROBOTIS-GIT/ROBOTIS-Documents/blob/master/wiki-images/OpenCR/arduino_mac_04.png?raw=true)

Type OpenCR into the textbox to find the OpenCR by ROBOTIS package. After it finds out, click Install.

![](http://turtlebot3.readthedocs.io/en/latest/_images/ide3.png)

After the installation, “INSTALLED” will be appeared.
![](http://turtlebot3.readthedocs.io/en/latest/_images/ide4.png)

See if OpenCR Board is now on the list of Tools → Board. Click this to import the OpenCR Board source.
![](https://github.com/ROBOTIS-GIT/ROBOTIS-Documents/blob/master/wiki-images/OpenCR/arduino_mac_05.png?raw=true)

### Port setting
This step shows the port setting for the program uploads. The OpenCR should be connected to the PC and the OpenCR via the USB ports.

Select Tools → Port → /dev/cu.usbmodem1411
```
The value of /dev/cu.usbmodem1411 may be different depending on the environment connected to the PC.
```

![](https://github.com/ROBOTIS-GIT/ROBOTIS-Documents/blob/master/wiki-images/OpenCR/arduino_mac_06.png?raw=true)

(TODO : the programmer in the picture should be changed into not the AVRISP mkll)




## Bootloader writing
The STM32F7xx, which is used for the main MCU on the OpenCR board, supports DFU(Device Firmware Upgrade). This enables the built-in bootloader of the MCU by itself to boot the DFU protocol by using USB, primarily for the bootloader initialization, the recovery mode, and the bootloader update. The biggest advantage to let the users be able to use bootloader with USB but no other JTAG equipment. Write the firmware by using the DFU mode which is embedded in MCU without writing / debugging equipment, such as STLink.

### Programmer Setting

Select Tools → DFU-UTIL

![](https://github.com/ROBOTIS-GIT/ROBOTIS-Documents/blob/master/wiki-images/OpenCR/arduino_mac_07.png?raw=true)


### Run DFU mode.
Press the Reset button while the Boot button is being pushed. This activates the DFU mode.

![](http://turtlebot3.readthedocs.io/en/latest/_images/ide8.png)

### Download the bootloader.

Click Tools → Burn Bootloader to download the bootloader.

![](https://github.com/ROBOTIS-GIT/ROBOTIS-Documents/blob/master/wiki-images/OpenCR/arduino_mac_08.png?raw=true)





