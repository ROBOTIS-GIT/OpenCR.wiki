## Overview
It is a built-in tilt sensor test on the OpenCR board.


## Test 

tilt sensor and led are connected to OpenCR. so that red/blue led is on/off when tilted and red/blue led is off/on when not tilted.
Connect the Tilt Sensor, Led_blue, and Led_red signal pins to D0, D1, and D2.

```
#define tilt     0
#define led_blue 1
#define led_red  2
```

It is a code that LED turns on and off s.

```C++

void setup()
{
  pinMode(tilt, INPUT);
  pinMode(led_blue, OUTPUT);
  pinMode(led_red, OUTPUT);
}

void loop()
{
  if(digitalRead(tilt) == HIGH)
  {
    digitalWrite(led_blue, HIGH);
    digitalWrite(led_red, LOW);
  }
  else
  {
    digitalWrite(led_blue, LOW);
    digitalWrite(led_red, HIGH);
  }
}
```

## Result

[![](https://img.youtube.com/vi/VejyCWv4FLc/0.jpg)](https://youtu.be/VejyCWv4FLc?list=PLRG6WP3c31_VTd-u90LVXaT1B8NMjCSoj)
