## Overview
OpenCR 보드의 EEPROM 라이브러리 테스트이다.

## Test
OpenCR은 EEPROM 메모리가 있지는 않아서, STM32F746에 내장되어 있는 플래시메모리의 일부를 EEPROM으로 에뮬레이션을 한다. 에뮬레이션 방법은 ST사에서 예제로 제공해 주는 방법을 사용하였다.
EEPROM으로 사용하는 영역은 아래 그림과 같이 0x08010000~0x08020000입니다. 2개의 섹터를 사용한다. 

![](https://github.com/ROBOTIS-GIT/ROBOTIS-Documents/blob/master/wiki-images/OpenCR/ex_eeprom_01.png?raw=true)

데이터 1개를 저장하기 위해서 32비트를 사용하고, 하위16비트는 저장할 데이터이고 상위16비트는 해당 데이터의 주소를 표시한다. 그리고 데이터를 저장할때는 항상 새로운 위치에 저장을 하게 된다. 데이터를 저장하다가 하나의 페이지를 모두 사용했을때 저장된 페이지에서 최신 값들만 새로운 페이지에 복사를 하고 기존 페이지는 삭제를 한다.
따라서 플래시메모리의 지우기 횟수를 줄여서 쓰기 수명을 늘리게 된다. 

![](https://github.com/ROBOTIS-GIT/ROBOTIS-Documents/blob/master/wiki-images/OpenCR/ex_eeprom_02.png?raw=true)

![](https://github.com/ROBOTIS-GIT/ROBOTIS-Documents/blob/master/wiki-images/OpenCR/ex_eeprom_03.png?raw=true)

EEPROM라이브러리를 사용하기 위해서 헤더를 추가해야 하고, 현재 EEPROM 최대 사이즈는 1KBytes 이다. EEPROM라이브러리는 아두이노에서 지원되는것을 그대로 포팅하였기에 기본 사용방법은 기존의 다른 아두이노 보드에서 사용방법과 동일 하다. 좀더 상세한 사용방법은 아두이노 사이트를 참조하면 된다. 

[https://www.arduino.cc/en/Reference/EEPROM](https://www.arduino.cc/en/Reference/EEPROM)

```C++
#include <EEPROM.h>
```

```C++
#include <EEPROM.h>

void setup() {
  // put your setup code here, to run once:
  Serial.begin(115200);
}

void loop() {
  // put your main code here, to run repeatedly:
  uint32_t tTime;
  static int i = 0;


  if( (millis()-tTime) > 100 )
  {
    Serial.print(EEPROM.read(0));
    Serial.print("\t");
    Serial.print(EEPROM.read(1));
    Serial.print("\t");
    Serial.print(EEPROM.read(2));
    Serial.println("\t");
   
    tTime = millis();
  }

  if (Serial.available())
  {
    uint8_t inByte = Serial.read();

    if( inByte == '1' )
    {
      EEPROM.write(0, i+1);
      EEPROM.write(1, i+2);
      EEPROM.write(2, i+3);
      i++;
    }
  }
}
```

## Result

[![](https://img.youtube.com/vi/wTTbqdFP8uc/0.jpg)](https://www.youtube.com/watch?v=wTTbqdFP8uc)





