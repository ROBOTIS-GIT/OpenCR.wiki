## Contents

 - [Overview](#overview)
 - [Preparations](#preparations)
 - [Memory Map](#memory-map)
 - [Pin Specifications](#pin-specifications)
 - [Boot Sequence](#boot-sequence)
 - [Communication protocol](#communication-protocol)
 - [Update Bootloader in Linux](#update-bootloader-in-linux)
 - [Firmware Recovery mode](#firmware-recovery-mode)


***



## Overview
휴머노이노 로봇인 OP3에 전원 및 센서 제어용으로 OpenCR이 사용된다. OP3를 위한 OpenCR의 펌웨어가 변경되었을 경우에는 아래 절차를 따라서 업데이트 하면 된다. 

## Preparations
OpenCR은 Arduino IDE를 통해서 개발하고 펌웨어를 다운로드하기때문에 사전에 Arduino IDE를 설치하고 OpenCR 보드 패키지도 같이 설치해야 한다. 다음 링크 문서를 통해 설치한다. 

*  [Install Arduino IDE and OpenCR](https://github.com/ROBOTIS-GIT/OpenCR/wiki/Arduino_Setup_Linux)


## Memory Map
The STM32F746 used in OpenCR has an internal flash memory of 1024KB, and each area is defined as follows. The bootloader is located at the lowest address in the flash memory and the bootloader is first executed when the power is turned on and reset.

![](https://github.com/ROBOTIS-GIT/ROBOTIS-Documents/blob/master/wiki-images/OpenCR/bootloader_01.png?raw=true)


## Pin Specifications

![](https://github.com/ROBOTIS-GIT/ROBOTIS-Documents/blob/master/wiki-images/OpenCR/bootloader_19.PNG?raw=true)


* USB Port
  - Connected to PC and recognized as serial port
  - A communication cable for downloading firmware through the bootloader.

* PUSH SW2
  - Press and hold the button when the power is on or reset to execute the bootloader
  - If the button is not pressed when the power is turned on, the bootloader is executed. If the firmware is in the flash memory, the bootloader executes the firmware.


## Boot Sequence

![](https://github.com/ROBOTIS-GIT/ROBOTIS-Documents/blob/master/wiki-images/OpenCR/bootloader_03.png?raw=true)

If the board is powered on or reset, if the SW2 button is pressed, it waits for commands from the PC in the boot loader state. If the SW2 button is not pressed, jump to the firmware if the firmware exists in the firmware area of ​​the flash memory and execute it.

## Communication protocol

### MavLink
