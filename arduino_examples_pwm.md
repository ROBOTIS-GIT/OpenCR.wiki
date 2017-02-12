## Overview
OpenCR 보드의 아두이노핀에서 PWM 출력 테스트이다.


## Test

OpenCR은 아두이노 우노와 동일한 핀 구성을 가지고 있다. 또한 PWM 출력도 동일한 포트에 매핑되어 있다. 따라서 아두이노 우노와 동일하게 analogWrite를 이용해서 해당 포트로 PWM 듀티비를 출력하면 되는데, 분해능은 8비트 임으로 0~255까지이고, 주파수는 50Khz이다.

![](https://github.com/ROBOTIS-GIT/ROBOTIS-Documents/blob/master/wiki-images/OpenCR/exam_pwm_01.png?raw=true)


6개의 모든 핀에 PWM 출력을 하는 예제이다.

```C++
int pwm_pins[6] = { 3, 5, 6, 9, 10, 11 };

void setup() {
  // put your setup code here, to run once:
}

void loop() {
  // put your main code here, to run repeatedly:
  int i;
  static uint8_t pwm_out = 0;

  for( i=0; i<6; i++ )
  {
    analogWrite(pwm_pins[i], pwm_out++);
  }
  delay(100);
}
```

## Result

[![](https://img.youtube.com/vi/de_K0mpgVcE/0.jpg)](https://www.youtube.com/watch?v=de_K0mpgVcE)

