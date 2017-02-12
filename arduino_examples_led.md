
## Overview
OpenCR 보드에 내장되어 있는 LED 관련 테스트이다. 


## Test 
OpenCR에서 사용 가능한 LED는 5개이며, USER1~4, 그리고 아두이노 기본 13번에 연결되어 있는 LED이다.
USER1~4번의 아두이노 핀번호는 아래와 같이 정의 되어 있음으로 해당 핀을 High/Low 출력하면 LED가 On/Off 됩니다. 
```
#define BDPIN_LED_USER_1        22
#define BDPIN_LED_USER_2        23
#define BDPIN_LED_USER_3        24
#define BDPIN_LED_USER_4        25
```

모든 LED를 순차적으로 On했다가 Off하는 코드이다.

```C++
int led_pin = 13;
int led_pin_user[4] = { BDPIN_LED_USER_1, BDPIN_LED_USER_2, BDPIN_LED_USER_3, BDPIN_LED_USER_4 };

void setup() {
  // Set up the built-in LED pin as an output:
  pinMode(led_pin, OUTPUT);
  pinMode(led_pin_user[0], OUTPUT);
  pinMode(led_pin_user[1], OUTPUT);
  pinMode(led_pin_user[2], OUTPUT);
  pinMode(led_pin_user[3], OUTPUT);

}

void loop() {
  int i;

  digitalWrite(led_pin, HIGH);  // set to as HIGH LED is turn-off
  delay(100);                   // Wait for 0.1 second
  digitalWrite(led_pin, LOW);   // set to as LOW LED is turn-on
  delay(100);                   // Wait for 0.1 second


  for( i=0; i<4; i++ )
  {
    digitalWrite(led_pin_user[i], HIGH);
    delay(100);
  }
  for( i=0; i<4; i++ )
  {
    digitalWrite(led_pin_user[i], LOW);
    delay(100);
  }
}
```

## Result

[![Everything Is AWESOME](https://youtu.be/VTz_iBqisFk/0.jpg)](https://www.youtube.com/watch?v=StTqXEQ2l-Y "Everything Is AWESOME")



