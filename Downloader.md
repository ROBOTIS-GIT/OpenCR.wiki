## Contents

 - [Overview](#overview)
 - [Preparations](#preparations)
 - [How to use](#how-to-use)
 - [examples](#examples)



***



## Overview

The PC program Downloader communicates with the boot loader and downloads the firmware from the PC to the firmware area of ​​the OpenCR board flash.

## Preparations

 * Support OS
  - Windows
  - Linux
  - Mac
 * Compiler in Windows
  - Qt 5.7
 * Compiler in Linux
  - gcc


## Hw to use

```
opencr_ld <Communication port> <Baudrate> <firmware binary> <Firmware execution status [0|1]>
```
 * Communication port: The serial port name is usually / dev / ttyACM0 for Linux, and it should be the same as the serial port connected to OpenCR.
 * Baudrate : The speed to communicate and input at 115200bps.
 * firmware binary : The firmware binary image has an extension of bin.
 * Firmware execution status : In case of 1, the firmware will be executed after downloading the firmware. If it is not input or if it is 0, only downloading the firmware is performed.

## Examples

### Linux/Mac
```
$ sudo opencr_ld /dev/ttyACM0 115200 ./opencrfw.bin 1
```

### Windows
```
opencr_ld.exe COM1 115200 ./opencrfw.bin 1
```

### Execution result

![](https://github.com/ROBOTIS-GIT/ROBOTIS-Documents/blob/master/wiki-images/OpenCR/downloader_01.png?raw=true)



## Download the executable file

https://github.com/ROBOTIS-GIT/OpenCR/tree/master/arduino/opencr_arduino/tools/opencr_tools_1.0.0  