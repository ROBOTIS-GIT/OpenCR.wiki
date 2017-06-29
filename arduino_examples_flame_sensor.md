## Overview
It is flame sensor test on the OpenCR board.

![](http://cafefiles.naver.net/MjAxNzAzMDZfMTQw/MDAxNDg4NzgxMDEzNjU5.U_-8ZkbAVUUeuHxKkHKwBe_tHtzcsIfXqIsoGVnahiwg.twvY1yjRGhfqPXmEC2gk0YaAtgqVsi6znTS76zyp4T0g.JPEG.rlaqhrud852/DFR0076_Diagram_en.png)

* PIN OUT
  - Blue : Signal
  - Red : Vcc 
  - Black : Gnd

* SPECIFICATION
  - [flame sensor specification](https://www.dfrobot.com/wiki/index.php/Flame_sensor_SKU:_DFR0076)
  - Detection range : 20cm(4.8V) ~ 100cm(1V)
  - Rang of Spectral Bandwidth : 760nm to 1100nm
  - Supply Voltage : 3.3V to 5V 
  - Interface : Analog

## Test 

If the flame is detected, I will try a simple test that turns on the led.
If you light near the sensor, it outputs a high value close to 1024, so if the output exceeds 800, it will turn on the led.
The connection circuit is connected to the VCC and GND of the sensor by 5V and GND of Arduino, and the signal value is connected to A0 of Arduino.

```
#define BDPIN_LED_USER_1        22
#define flame 0
```

It is a code that sequentially turns on and off all the LEDs.

```C++

void setup()
{
  Serial.begin(9600);
  pinMode(BDPIN_LED_USER_1, OUTPUT);
}

void loop()
{
  int val;
  val=analogRead(flame);

  if(val>800)
  {
    digitalWrite(BDPIN_LED_USER_1, LOW);
  }
  else
  {
    digitalWrite(BDPIN_LED_USER_1, HIGH);
  } 

  Serial.println(val,DEC);
  delay(100);
}

```

## Result

[![](https://img.youtube.com/vi/DcDFl4UjUos/0.jpg)](https://youtu.be/DcDFl4UjUos?list=PLRG6WP3c31_VTd-u90LVXaT1B8NMjCSoj)