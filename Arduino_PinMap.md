## 목차

 - [아두이노 호환 커넥터](#아두이노-호환-커넥터)
 - [USER LED](#user-led)
 - [Dip Switch](#dip-switch)
 - [GPIO](#gpio)
 - [OLLO 커넥터](#ollo-커넥터)
 - [다이나믹셀 커넥터](#다이나믹셀-커넥터)
 - [Push Switch](#push-switch)
 - [아두이노 기본 핀맵](#아두이노-기본-핀맵)
 - [OpenCR용 추가 핀맵](#opencr용-추가-핀맵)



***





## 아두이노 호환 커넥터

OpenCR은 아두이노 우노와 핀배열이 같은 아두이노 커넥터가 포함되어 있다. 따라서 아두이노 핀맵은 기존의 아두이노 우노와 동일 함으로 아두이노 우노 핀맵을 참고하면 된다.

### OpenCR 아두이노 호환 커넥터 
![](https://github.com/ROBOTIS-GIT/ROBOTIS-Documents/blob/master/wiki-images/OpenCR/arduino_pinmap_01.png?raw=true)

### 아두이노 우노 커넥터 핀맵
![](https://github.com/ROBOTIS-GIT/ROBOTIS-Documents/blob/master/wiki-images/OpenCR/arduino_pinmap_02.png?raw=true)


## USER LED
OpenCR 추가 LED는 4개로 구성되어 있으며 아두이노 핀 22~25로 매핑되어 있다. 

![](https://github.com/ROBOTIS-GIT/ROBOTIS-Documents/blob/master/wiki-images/OpenCR/arduino_pinmap_03.png?raw=true)


## Dip Switch

![](https://github.com/ROBOTIS-GIT/ROBOTIS-Documents/blob/master/wiki-images/OpenCR/arduino_pinmap_04.png?raw=true)


## GPIO
18핀의 일반 GPIO확장 커넥터가 있으며, 해당 커넥터의 핀들도 아두이노의 GPIO핀으로 매핑되어 있다. 아래 핀번호는 아두이노 핀번호이다.

![](https://github.com/ROBOTIS-GIT/ROBOTIS-Documents/blob/master/wiki-images/OpenCR/arduino_pinmap_05.png?raw=true)


## OLLO 커넥터 

![](https://github.com/ROBOTIS-GIT/ROBOTIS-Documents/blob/master/wiki-images/OpenCR/arduino_pinmap_06.png?raw=true)


## 다이나믹셀 커넥터 

![](https://github.com/ROBOTIS-GIT/ROBOTIS-Documents/blob/master/wiki-images/OpenCR/arduino_pinmap_07.png?raw=true)


## Push Switch

![](https://github.com/ROBOTIS-GIT/ROBOTIS-Documents/blob/master/wiki-images/OpenCR/arduino_pinmap_08.png?raw=true)


## 아두이노 Pin Map
0~21번까지는 아두이노 우노와 동일한 핀맵이며 그 이후 부터는 OpenCR에 추가된 핀에 대한 매핑이다. 

### 아두이노 기본 핀맵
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

### OpenCR용 추가 핀맵
Arduino Pin Number | Function | 1 | 2 | 3 
--- | --- | --- | --- | --- 
22 | BDPIN_LED_USER1 ||
23 | BDPIN_LED_USER2 ||
24 | BDPIN_LED_USER3 ||
25 | BDPIN_LED_USER4 ||
26 | BDPIN_DIP_SW_1 ||
27 | BDPIN_DIP_SW_2 ||
28 | BDPIN_SPI_CS_IMU ||




