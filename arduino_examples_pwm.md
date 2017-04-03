## Overview
This is the PWM output test from the Arundin pin of the OpenCR board.


## Test

OpenCR has the same pin configuration as Arduino Uno. The PWM output is also mapped to the same port. Therefore, analogueWrite is used to output the PWM duty ratio to the corresponding ports. The resolution is 8 bits, from 0 to 255, and the frequency is 50 KHz.

![](https://github.com/ROBOTIS-GIT/ROBOTIS-Documents/blob/master/wiki-images/OpenCR/exam_pwm_01.png?raw=true)


This is an example of PWM output on all six pins.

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

