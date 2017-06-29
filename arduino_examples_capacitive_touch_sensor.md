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

#define SensorINPUT 0
#define LED_1 25
#define LED_2 24
#define LED_3 23
#define LED_4 22

int LED[] = {LED_1, LED_2, LED_3, LED_4};
int i = 0;

void setup()
{
  pinMode(SensorINPUT, INPUT);
  pinMode(LED_1, OUTPUT);
  pinMode(LED_2, OUTPUT);
  pinMode(LED_3, OUTPUT);
  pinMode(LED_4, OUTPUT);
}

void loop()
{
  if (digitalRead(SensorINPUT) == HIGH )
  {
    for(i=0; i<4; i++)
    {
      digitalWrite(LED[i], LOW);
      delay(100);
      digitalWrite(LED[i], HIGH);
    }
  }
  if (digitalRead(SensorINPUT) == LOW )
  {
    for(i=0; i<4; i++)
    {
      digitalWrite(LED[i], HIGH);
    }
  }
}

```

## Result

.. raw:: html

<iframe width="560" height="315" src="https://www.youtube.com/embed/eqZsd12g0VI?list=PLRG6WP3c31_VTd-u90LVXaT1B8NMjCSoj" frameborder="0" allowfullscreen></iframe>