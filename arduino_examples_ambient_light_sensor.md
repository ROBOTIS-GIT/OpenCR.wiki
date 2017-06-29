## Overview
It is a built-in ambient light sensor test on the OpenCR board.


## Test 
There are 5 LEDs available in OpenCR, USER1 ~ 4, and the LED connected to base 13 of Arduino.
USER1 ~ 4 arduino pin numbers are defined as follows. When the corresponding pin is output as High / Low, the LED turns on / off.
```
#define BDPIN_LED_USER_1        22
#define BDPIN_LED_USER_2        23
#define BDPIN_LED_USER_3        24
#define BDPIN_LED_USER_4        25
```

It is a code that sequentially turns on and off all the LEDs.

```C++
#define LOW 1
#define HIGH 0

void setup()
{
  Serial.begin(9600);
  pinMode(23, OUTPUT);
  pinMode(24, OUTPUT);
  pinMode(25, OUTPUT);
}

void loop()
{
  if(analogRead(0)<200)
  {
    digitalWrite(23, HIGH);
    digitalWrite(24, HIGH);
    digitalWrite(25, HIGH);
  }
  else if(analogRead(0)>200 && analogRead(0)<300)
  {
    digitalWrite(23, LOW);
    digitalWrite(24, HIGH);
    digitalWrite(25, HIGH);
  }
  else if (analogRead(0)>300 && analogRead(0)<400)
  {
    digitalWrite(23, LOW);
    digitalWrite(24, LOW);
    digitalWrite(25, HIGH);
  }
  else if (analogRead(0)>400 && analogRead(0)<500)
  {
    digitalWrite(23, LOW);
    digitalWrite(24, LOW);
    digitalWrite(25, LOW);
  }
  Serial.println(analogRead(0), DEC);
  delay(100);
}
```

## Result

.. raw:: html

<iframe width="560" height="315" src="https://www.youtube.com/embed/eqZsd12g0VI?list=PLRG6WP3c31_VTd-u90LVXaT1B8NMjCSoj" frameborder="0" allowfullscreen></iframe>

