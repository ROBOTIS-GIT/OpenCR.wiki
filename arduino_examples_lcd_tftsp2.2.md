## Overview

Let's use TFT LCD for Arduino on OpenCR board.
The used LCD is http://www.elecfreaks.com/store/tft22sp-shield-p-687.html.
SD card socket is connected together, SD is connected to hardware SPI port and LCD is connected to general GPIO. Therefore, since the LCD output needs to make the SPI with the GPIO, the speed is slower than the hardware SPI.

![](https://github.com/ROBOTIS-GIT/ROBOTIS-Documents/blob/master/wiki-images/OpenCR/ex_lcd_1_01.png?raw=true) 

The LCD pin connections are shown below.
```
#define TFT_DC      6
#define TFT_CS       7
#define TFT_MOSI  3
#define TFT_MISO  2
#define TFT_CLK     4
#define TFT_RST     5
```

## Test
You need to install the necessary libraries to use the TFT LCD. First, select Sketch -> Include Library -> Manage Library.

![](https://github.com/ROBOTIS-GIT/ROBOTIS-Documents/blob/master/wiki-images/OpenCR/ex_lcd_1_02.png?raw=true) 

If you enter gfx as search in the library manager, Adafruit GFX Library comes out and installs.

![](https://github.com/ROBOTIS-GIT/ROBOTIS-Documents/blob/master/wiki-images/OpenCR/ex_lcd_1_03.png?raw=true) 

Download the library that modified the interface for the OpenCR board. Download from the lower hub address.

[https://github.com/ROBOTIS-GIT/OpenCR/blob/master/arduino/opencr_arduino/libraries.zip](https://github.com/ROBOTIS-GIT/OpenCR/blob/master/arduino/opencr_arduino/libraries.zip) 

Unzip the downloaded library file and copy the OpenCR_ILI9341 folder under My Folder-> Arduino-> Libraries folder. You can see that it is with Adafruit_GFX_Library which was downloaded already.

![](https://github.com/ROBOTIS-GIT/ROBOTIS-Documents/blob/master/wiki-images/OpenCR/ex_lcd_1_04.png?raw=true)  


There is a basic example of the OpenCR ILI9341 library in the example menu.


## Result

Graphic test

[https://github.com/ROBOTIS-GIT/OpenCR/blob/master/arduino/opencr_arduino/libraries/OpenCR_ILI9341/examples/graphicstest/graphicstest.ino](https://github.com/ROBOTIS-GIT/OpenCR/blob/master/arduino/opencr_arduino/libraries/OpenCR_ILI9341/examples/graphicstest/graphicstest.ino)

[![](https://img.youtube.com/vi/OCnmzUBvMZ4/0.jpg)](https://www.youtube.com/watch?v=OCnmzUBvMZ4)


Graph test

[https://github.com/ROBOTIS-GIT/OpenCR/blob/master/arduino/opencr_arduino/libraries/OpenCR_ILI9341/examples/dxl_ollo/dxl_ollo.ino](https://github.com/ROBOTIS-GIT/OpenCR/blob/master/arduino/opencr_arduino/libraries/OpenCR_ILI9341/examples/dxl_ollo/dxl_ollo.ino)
 
[![](https://img.youtube.com/vi/y4if5J_upyY/0.jpg)](https://www.youtube.com/watch?v=y4if5J_upyY) 

Scroll test

[https://github.com/ROBOTIS-GIT/OpenCR/blob/master/arduino/opencr_arduino/libraries/OpenCR_ILI9341/examples/scroll/scroll.ino](https://github.com/ROBOTIS-GIT/OpenCR/blob/master/arduino/opencr_arduino/libraries/OpenCR_ILI9341/examples/scroll/scroll.ino)

[![](https://img.youtube.com/vi/rnW8N7Xe2KM/0.jpg)](https://www.youtube.com/watch?v=rnW8N7Xe2KM) 
