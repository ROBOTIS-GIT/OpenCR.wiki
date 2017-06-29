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
#define HIGH 0
#define LOW 1

#define led_1 25
#define led_2 24
#define led_3 23
#define led_4 22

const int analogInPin = A0;
int sensorValue = 0;

void setup()
{
  Serial.begin(9600);
  pinMode(led_1, OUTPUT);
  pinMode(led_2, OUTPUT);
  pinMode(led_3, OUTPUT);
  pinMode(led_4, OUTPUT);
}

void loop()
{
  sensorValue = analogRead(analogInPin);
  Serial.print(" sensorValue : ");
  Serial.println(sensorValue);

  if(sensorValue>0 && sensorValue<50)
  {
    digitalWrite(25, HIGH);
    digitalWrite(24, LOW);
    digitalWrite(23, LOW);
    digitalWrite(22, LOW);
  }
  if(sensorValue>50 && sensorValue<100)
  {
    digitalWrite(25, HIGH);
    digitalWrite(24, HIGH);
    digitalWrite(23, LOW);
    digitalWrite(22, LOW);
  }
  if(sensorValue>100 && sensorValue<150)
  {
    digitalWrite(25, HIGH);
    digitalWrite(24, HIGH);
    digitalWrite(23, HIGH);
    digitalWrite(22, LOW);
  }
  if(sensorValue>200 && sensorValue<250)
  {
    digitalWrite(25, HIGH);
    digitalWrite(24, HIGH);
    digitalWrite(23, HIGH);
    digitalWrite(22, HIGH);
  }
  delay(100);
}
```

## Result

.. raw:: html

<iframe width="560" height="315" src="https://www.youtube.com/embed/eqZsd12g0VI?list=PLRG6WP3c31_VTd-u90LVXaT1B8NMjCSoj" frameborder="0" allowfullscreen></iframe>
