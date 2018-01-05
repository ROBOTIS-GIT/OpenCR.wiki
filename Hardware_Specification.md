## Index

 - [Specification](#specification)
 - [Downloads](#downloads)


***


## Specification


![](https://github.com/ROBOTIS-GIT/ROBOTIS-Documents/blob/master/wiki-images/OpenCR/specification_01.png?raw=true)

### Microcontroller
 * STM32F746NGH6 (LQFP144)
   * 32-bit ARM Cortex®-M7 with  FPU (216 MHz, 462 DMIPS)
   * 1-Mbyte Flash memory, 320-Kbyte RAM, L1 cache

### Sensor
 * InvenSense MPU9250
   * 3-axis  gyroscope
   * 3-axis  accelerometer
   * 3-axis  magnetometer 
   * SPI Comunication

### Digital I/O
 * 18 x GPIO
 * 6 x PWM
 * 3 x UART
 * 1 x I2C
 * 1 x SPI
 * 1 x CAN
 * 2 x Push Button
 * 2 x Dip Switch
 * 4 x User LED

### Analog Input
 * 6 x ADC Channels(8bit)

### Dynamixel Interface
 * 3 x RS485
 * 3 x TTL

### ROBOTIS Dynamixel Interface
 * 3 x RS485
 * 3 x TTL

### ROBOTIS OLLO Interface
 * 4 x 5pin OLLO

### Powers
 * External input source 
   * 5V USB 
   * 7-24 V (Battery or SMPS)
 * External output source 
    * 12V@1A
    * 5V@4A
    * 3.3V@800mA
 * Power LED: LD1 (red, 3.3 V power on)
 * Reset button x 1 (for power reset of board)
 * Power on/off switch x 1


## Downloads
 * [BOM](https://github.com/ROBOTIS-GIT/OpenCR-Hardware/tree/master/BOM)
 * [Schematic](https://github.com/ROBOTIS-GIT/OpenCR-Hardware/tree/master/Schematic)
 * [PCB](https://github.com/ROBOTIS-GIT/OpenCR-Hardware/tree/master/CAD)


## Pin Specification

### Power Pins

![](https://github.com/ROBOTIS-GIT/ROBOTIS-Documents/blob/master/wiki-images/OpenCR/specification_02.png?raw=true)


### Dynamixel Pins

![](https://github.com/ROBOTIS-GIT/ROBOTIS-Documents/blob/master/wiki-images/OpenCR/specification_03.png?raw=true)


### UART Pins

![](https://github.com/ROBOTIS-GIT/ROBOTIS-Documents/blob/master/wiki-images/OpenCR/specification_04.png?raw=true)


### OLLO Pins

![](https://github.com/ROBOTIS-GIT/ROBOTIS-Documents/blob/master/wiki-images/OpenCR/specification_05.png?raw=true)


### JTAG Pins

![](https://github.com/ROBOTIS-GIT/ROBOTIS-Documents/blob/master/wiki-images/OpenCR/specification_06.png?raw=true)


### GPIO Pins

![](https://github.com/ROBOTIS-GIT/ROBOTIS-Documents/blob/master/wiki-images/OpenCR/specification_07.png?raw=true)


### CAN Pins

![](https://github.com/ROBOTIS-GIT/ROBOTIS-Documents/blob/master/wiki-images/OpenCR/specification_08.png?raw=true)