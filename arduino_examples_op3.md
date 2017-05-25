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


## OP3 기본 펌웨어 다운로드
OpenCR의 펌웨를 업데이트를 하기위해서는 아래 그림과 같이 OP3의 앞면 커버를 열고 USB를 PC에 연결한다.  

![](https://github.com/ROBOTIS-GIT/ROBOTIS-Documents/blob/master/wiki-images/OpenCR/op3_01.png?raw=true)


USB를 연결한 후에 Arduino IDE에서 Tools->Board->OpenCR Board를 선택한다.

![](http://turtlebot3.robotis.com/en/latest/_images/ide5.png)

Tools->Port는 보드가 연결된 포트로 변경한다. 

![](https://camo.githubusercontent.com/718a761491631c1b84dbcfd3c7d34bcedff8e94c/687474703a2f2f747572746c65626f74332e72656164746865646f63732e696f2f656e2f6c61746573742f5f696d616765732f696465362e706e67)

Arduino IDE의 Examples에서 OP3용 펌웨어를 선택한다. 

![](https://github.com/ROBOTIS-GIT/ROBOTIS-Documents/blob/master/wiki-images/OpenCR/op3_02.png?raw=true)

다음 그림의 빨간색 원형을 표시한 Arduino IDE의 아이콘을 클릭하면 펌웨어를 빌드하고 다운로드 한다. 다운로드가 완료되면 자동으로 펌웨어가 실행된다.

![](https://github.com/ROBOTIS-GIT/ROBOTIS-Documents/blob/master/wiki-images/OpenCR/op3_03.png?raw=true)


port
  - A communication cable for downloading firmware through the bootloader.

* PUSH SW2
  - Press and hold the button when the power is on or reset to execute the bootloader
  - If the button is not pressed when the power is turned on, the bootloader is executed. If the firmware is in the flash memory, the bootloader executes the firmware.


## Boot Sequence

![](https://github.com/ROBOTIS-GIT/ROBOTIS-Documents/blob/master/wiki-images/OpenCR/bootloader_03.png?raw=true)

If the board is powered on or reset, if the SW2 button is pressed, it waits for commands from the PC in the boot loader state. If the SW2 button is not pressed, jump to the firmware if the firmware exists in the firmware area of ​​the flash memory and execute it.

## Communication protocol

### MavLink
