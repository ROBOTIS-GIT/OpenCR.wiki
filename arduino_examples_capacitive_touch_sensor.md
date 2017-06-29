## Overview
It is capacitive touch sensor test on the OpenCR board.

![](http://cafefiles.naver.net/MjAxNzAzMDJfNjAg/MDAxNDg4NDM4NTk0NjE4.FoTULW1LnGPWnuh-ltmoRydkbiQlgh__PvBMi4Zjr6Eg.sivx1oXJmnBvqmu9UdxzETAwFoJ0gwH7YCokWcnJm-og.JPEG.rlaqhrud852/541px-Touch_Sensor_Connection_Diagram.png)

* PIN OUT
  - Green : Signal
  - Red : Vcc
  - Black : Gnd

* SPECIFICATION
  - [capacitive touch sensor specification](https://www.dfrobot.com/wiki/index.php/DFRobot_Capacitive_Touch_Sensor_SKU:DFR0030)
  - Supply Voltage : 3.3V to 5V 
  - Interface : Digital

## Test 

When you put your hand on the sensor, the led flashes sequentially and then the LED turns off when you take your hand.
Below is a pin connection diagram.
Because it is a digital sensor, VCC, GND, and signal of sensor are connected to 5V, GND, D0 of OpenCR.

```
#define SensorINPUT 0
#define BDPIN_LED_USER_1        22
#define BDPIN_LED_USER_2        23
#define BDPIN_LED_USER_3        24
#define BDPIN_LED_USER_4        25
```

It is a code that sequentially turns on and off all the LEDs.

```C++

int LED[] = {BDPIN_LED_USER_1, BDPIN_LED_USER_2, BDPIN_LED_USER_3, BDPIN_LED_USER_4};
int i = 0;

void setup()
{
  pinMode(SensorINPUT, INPUT);
  pinMode(BDPIN_LED_USER_1, OUTPUT);
  pinMode(BDPIN_LED_USER_2, OUTPUT);
  pinMode(BDPIN_LED_USER_3, OUTPUT);
  pinMode(BDPIN_LED_USER_4, OUTPUT);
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

[![](https://img.youtube.com/vi/CtYwSdOD1wI/0.jpg)](https://youtu.be/CtYwSdOD1wI?list=PLRG6WP3c31_VTd-u90LVXaT1B8NMjCSoj)