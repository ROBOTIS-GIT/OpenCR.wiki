## Contents

 - [Arduino compatible connector](#arduino-compatible-connector)
 - [USER LED](#user-led)
 - [Dip Switch](#dip-switch)
 - [GPIO](#gpio)
 - [OLLO connector](#ollo-connector)
 - [Dynamixel connector](#Dynamixel-connector)
 - [Push Switch](#push-switch)
 - [Arduino base pin map](#arduino-base-pin-map)
 - [Additional pinmap for OpenCR](#additional-pinmap-for-opencr)



***





## Arduino compatible connector

OpenCR includes a connector with the same pinout as the Arduino Uno pinmap.

### OpenCR Arduino compatible connector
![](https://github.com/ROBOTIS-GIT/ROBOTIS-Documents/blob/master/wiki-images/OpenCR/arduino_pinmap_01.png?raw=true)

Arduino Pin Number | Function | 1 | 2 | 3 
--- | --- | --- | --- | --- 
0 | UART RXD | UART6_RX
1 | UART TXD | UART6 TX
2 | |||EXTI_0
3 | PWM | TIM3_CH1 ||EXTI_1
4 | |||EXTI_2
5 | PWM|TIM1_CH1 ||
6 | PWM|TIM2_CH3||
7 | |||EXTI_3
8 | |||EXTI_4
9 | PWM | TIM9_CH2 ||
10 | PWM/NSS | TIM11_CH1 | SPI2_NSS |
11 | PWM/MOSI | TIM12_CH2 | SPI2_MOSI |
12 | MISO ||SPI2_MISO |
13 | SCK ||SPI2_SCK |
14 | SDA ||I2C1_SDA |
15 | SCL ||I2C1_SCL|
16 | ADC | A0 ||
17 | ADC | A1 ||
18 | ADC | A2 ||
19 | ADC | A3 ||
20 | ADC | A4 ||
21 | ADC | A5 ||

## USER LED
The OpenCR additional LEDs consist of four LEDs and are mapped to Arupinopin 22-25.

![](https://github.com/ROBOTIS-GIT/ROBOTIS-Documents/blob/master/wiki-images/OpenCR/arduino_pinmap_03.png?raw=true)


Name   | Arduino Pin | Pin Name |
---    | ---         | ---      |
USER1  | 22          | BDPIN_LED_USER_1 
USER2  | 23          | BDPIN_LED_USER_2 
USER3  | 24          | BDPIN_LED_USER_3 
USER4  | 25          | BDPIN_LED_USER_4 
STS    | 36          | BDPIN_LED_STATUS
Arduino| 13          | LED_BUILTIN    


## Dip Switch

![](https://github.com/ROBOTIS-GIT/ROBOTIS-Documents/blob/master/wiki-images/OpenCR/arduino_pinmap_04.png?raw=true)

Arduino Pin | Pin Name |
---         | ---      |
26          | BDPIN_DIP_SW_1           
27          | BDPIN_DIP_SW_2    


## GPIO
It has an 18-pin common GPIO expansion connector and is mapped to the GPIO pin of the Arduino. The pin number below is the arduino pin number.

![](https://github.com/ROBOTIS-GIT/ROBOTIS-Documents/blob/master/wiki-images/OpenCR/arduino_pinmap_05.png?raw=true)


## OLLO connector

![](https://github.com/ROBOTIS-GIT/ROBOTIS-Documents/blob/master/wiki-images/OpenCR/arduino_pinmap_06.png?raw=true)


## Dynamixel connector 

![](https://github.com/ROBOTIS-GIT/ROBOTIS-Documents/blob/master/wiki-images/OpenCR/arduino_pinmap_07.png?raw=true)


## Push Switch

![](https://github.com/ROBOTIS-GIT/ROBOTIS-Documents/blob/master/wiki-images/OpenCR/arduino_pinmap_08.png?raw=true)


## Arduino Pin Map
The pins 0 to 21 are the same pin as the Arduino Uno, and thereafter they are mapped to the pins added to OpenCR.

### Arduino base pin map
Arduino Pin Number | Function | 1 | 2 | 3 
--- | --- | --- | --- | --- 
0 | UART RXD | UART6_RX
1 | UART TXD | UART6 TX
2 | |||EXTI_0
3 | PWM | TIM3_CH1 ||EXTI_1
4 | |||EXTI_2
5 | PWM|TIM1_CH1 ||
6 | PWM|TIM2_CH3||
7 | |||EXTI_3
8 | |||EXTI_4
9 | PWM | TIM9_CH2 ||
10 | PWM/NSS | TIM11_CH1 | SPI2_NSS |
11 | PWM/MOSI | TIM12_CH2 | SPI2_MOSI |
12 | MISO ||SPI2_MISO |
13 | SCK ||SPI2_SCK |
14 | SDA ||I2C1_SDA |
15 | SCL ||I2C1_SCL|
16 | ADC | A0 ||
17 | ADC | A1 ||
18 | ADC | A2 ||
19 | ADC | A3 ||
20 | ADC | A4 ||
21 | ADC | A5 ||

### Additional pinmap for OpenCR
Arduino Pin Number | Function | 1 | 2 | 3 
--- | --- | --- | --- | --- 
22 | BDPIN_LED_USER1 ||
23 | BDPIN_LED_USER2 ||
24 | BDPIN_LED_USER3 ||
25 | BDPIN_LED_USER4 ||
26 | BDPIN_DIP_SW_1 ||
27 | BDPIN_DIP_SW_2 ||
28 | BDPIN_SPI_CS_IMU ||




