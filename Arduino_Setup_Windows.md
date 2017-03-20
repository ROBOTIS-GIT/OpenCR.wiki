



## Install Virtual COM Port Driver
OpenCR을 윈도우에서 사용하기 위해서는 USB CDC 드라이버가 필요하다. USB 드라이버는 ST사에서 제공하는 버전을 설치하면 된다. 

[http://www.st.com/en/development-tools/stsw-stm32102.html](http://www.st.com/en/development-tools/stsw-stm32102.html)


## Install WinUSB Driver
OpenCR의 DFU모드를 이용하여 부트로더를 윈도우즈에서 업로드하기 위해서는 WinUSB 드라이버 설치가 필요하다. 
드라이버 설치는 zadig프로그램을 이용하여 설치를 하며, 아래 링크에서 다운로드 한다. 

[http://zadig.akeo.ie/](http://zadig.akeo.ie/)


zadig를 실행하고 모든 USB장치를 볼수 있도록 List All Devices옵션을 선택한다. 
![](https://github.com/ROBOTIS-GIT/ROBOTIS-Documents/blob/master/wiki-images/OpenCR/dfu_1.png?raw=true)


OpenCR보드를 DFU모드로 변경하고 STM32 BOOTLOADER를 선택한 다음 WinUSB 드라이버로 설치한다. 
![https://github.com/ROBOTIS-GIT/ROBOTIS-Documents/blob/master/wiki-images/OpenCR/dfu_2.png?raw=true](https://github.com/ROBOTIS-GIT/ROBOTIS-Documents/blob/master/wiki-images/OpenCR/dfu_2.png?raw=true)


## Writting bootloader 

 - [Writting bootloader in Arduino IDE](https://github.com/ROBOTIS-GIT/OpenCR/wiki/Arduino_Setup_Linux#bootloader-writing)
