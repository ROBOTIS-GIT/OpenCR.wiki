## Overview

OpenCR 보드에 아두이노용 TFT LCD를 사용해보자.
사용한 LCD는 http://www.elecfreaks.com/store/tft22sp-shield-p-687.html 이다.
SD 카드 소켓이 같이 연결되어 있고, SD는 하드웨어 SPI포트에 LCD는 일반 GPIO에 연결되어 있다. 따라서 LCD 출력은 GPIO를 가지고 SPI를 만들어야 하기때문에 속도가 하드웨어 SPI비해서는 느리다.

![](https://github.com/ROBOTIS-GIT/ROBOTIS-Documents/blob/master/wiki-images/OpenCR/ex_lcd_1_01.png?raw=true) 

LCD 핀 연결은 아래와 같다.
```
#define TFT_DC      6
#define TFT_CS       7
#define TFT_MOSI  3
#define TFT_MISO  2
#define TFT_CLK     4
#define TFT_RST     5
```

## Test
TFT LCD 사용을 위해서 필요한 라이브러리를 설치해야 한다. 우선 스케치->라이브러리 포함하기->라이브러리 관리를 선택한다. 

![](https://github.com/ROBOTIS-GIT/ROBOTIS-Documents/blob/master/wiki-images/OpenCR/ex_lcd_1_02.png?raw=true) 

라이브러리 매니저에서 검색으로 gfx를 입력하면 Adafruit GFX Library가 나오고 설치를 한다.

![](https://github.com/ROBOTIS-GIT/ROBOTIS-Documents/blob/master/wiki-images/OpenCR/ex_lcd_1_03.png?raw=true) 

OpenCR 보드용으로 인터페이스를 수정한 라이브러리를 다운로드 한다. 아래 깃허브 주소에서 다운로드 한다.

[https://github.com/ROBOTIS-GIT/OpenCR/blob/master/arduino/opencr_arduino/libraries.zip](https://github.com/ROBOTIS-GIT/OpenCR/blob/master/arduino/opencr_arduino/libraries.zip) 

다운받은 라이브러리 파일을 압축을 풀고 OpenCR_ILI9341 폴더를 내폴더->Arduino->Libraries 폴더 밑에 복사한다. 기존에 다운 받은 Adafruit_GFX_Library와 함께 있는것을 확인 할 수 있다.

![](https://github.com/ROBOTIS-GIT/ROBOTIS-Documents/blob/master/wiki-images/OpenCR/ex_lcd_1_04.png?raw=true)  

예제 메뉴에서 OpenCR ILI9341 라이브러리의 기본 예제가 있음으로 이를 참고하면 된다.


## Result

그래픽 테스트 

[https://github.com/ROBOTIS-GIT/OpenCR/blob/master/arduino/opencr_arduino/libraries/OpenCR_ILI9341/examples/graphicstest/graphicstest.ino](https://github.com/ROBOTIS-GIT/OpenCR/blob/master/arduino/opencr_arduino/libraries/OpenCR_ILI9341/examples/graphicstest/graphicstest.ino)

[![](https://img.youtube.com/vi/OCnmzUBvMZ4/0.jpg)](https://www.youtube.com/watch?v=OCnmzUBvMZ4)


그래프 테스트

[https://github.com/ROBOTIS-GIT/OpenCR/blob/master/arduino/opencr_arduino/libraries/OpenCR_ILI9341/examples/dxl_ollo/dxl_ollo.ino](https://github.com/ROBOTIS-GIT/OpenCR/blob/master/arduino/opencr_arduino/libraries/OpenCR_ILI9341/examples/dxl_ollo/dxl_ollo.ino)
 
[![](https://img.youtube.com/vi/y4if5J_upyY/0.jpg)](https://www.youtube.com/watch?v=y4if5J_upyY) 

스크롤 테스트

[https://github.com/ROBOTIS-GIT/OpenCR/blob/master/arduino/opencr_arduino/libraries/OpenCR_ILI9341/examples/scroll/scroll.ino](https://github.com/ROBOTIS-GIT/OpenCR/blob/master/arduino/opencr_arduino/libraries/OpenCR_ILI9341/examples/scroll/scroll.ino)

[![](https://img.youtube.com/vi/rnW8N7Xe2KM/0.jpg)](https://www.youtube.com/watch?v=rnW8N7Xe2KM) 
