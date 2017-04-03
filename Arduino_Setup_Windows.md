



## Install Virtual COM Port Driver
To use OpenCR's USB port as a serial port in Windows, you need a USB CDC driver. You can install the USB driver provided by ST.

[http://www.st.com/en/development-tools/stsw-stm32102.html](http://www.st.com/en/development-tools/stsw-stm32102.html)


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
