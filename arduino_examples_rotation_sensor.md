## Overview
It is a built-in rotation sensor test on the OpenCR board.

[rotation sensor specification](https://www.dfrobot.com/wiki/index.php/Digital_Tilt_Sensor_SKU:DFR0028
)

![](http://cafefiles.naver.net/MjAxNzAzMDJfNzgg/MDAxNDg4NDI5NDUxNzgx.nzyQ-CwoEiaaKfhNKNsr5ZcsuXc8iayhlhajk2RHqnYg.gLII-64BR55-Ia5B73-gsOMwhTgx8gc1ZNUD7n8-GWgg.PNG.rlaqhrud852/DRF0058_pin.png)

Operating Voltage: +3.3-5V DC

Signal Type: analog signal

Interface Mode: Gravity interface (PH2.0-3)

Rotation Angle: 3600 degrees

## Test 

Since the rotation sensor is an analog sensor, the output value varies depending on the degree of rotation.
Rotation Sensor is used to show the flashing LED according to the degree of rotation,
The signal pin is connected to A0 of OpenCR.

```
#define BDPIN_LED_USER_1        22
#define BDPIN_LED_USER_2        23
#define BDPIN_LED_USER_3        24
#define BDPIN_LED_USER_4        25
```

It is a code that sequentially turns on and off all the LEDs.

```C++

const int analogInPin = A0;
int sensorValue = 0;

void setup()
{
  Serial.begin(9600);
  pinMode(BDPIN_LED_USER_4, OUTPUT);
  pinMode(BDPIN_LED_USER_3, OUTPUT);
  pinMode(BDPIN_LED_USER_2, OUTPUT);
  pinMode(BDPIN_LED_USER_1, OUTPUT);
}

void loop()
{
  sensorValue = analogRead(analogInPin);
  Serial.print(" sensorValue : ");
  Serial.println(sensorValue);

  if(sensorValue>0 && sensorValue<50)
  {
    digitalWrite(BDPIN_LED_USER_4, LOW);
    digitalWrite(BDPIN_LED_USER_3, HIGH);
    digitalWrite(BDPIN_LED_USER_2, HIGH);
    digitalWrite(BDPIN_LED_USER_1, HIGH);
  }
  if(sensorValue>50 && sensorValue<100)
  {
    digitalWrite(BDPIN_LED_USER_4, LOW);
    digitalWrite(BDPIN_LED_USER_3, LOW);
    digitalWrite(BDPIN_LED_USER_2, HIGH);
    digitalWrite(BDPIN_LED_USER_1, HIGH);
  }
  if(sensorValue>100 && sensorValue<150)
  {
    digitalWrite(BDPIN_LED_USER_4, LOW);
    digitalWrite(BDPIN_LED_USER_3, LOW);
    digitalWrite(BDPIN_LED_USER_2, LOW);
    digitalWrite(BDPIN_LED_USER_1, HIGH);
  }
  if(sensorValue>200 && sensorValue<250)
  {
    digitalWrite(BDPIN_LED_USER_4, LOW);
    digitalWrite(BDPIN_LED_USER_3, LOW);
    digitalWrite(BDPIN_LED_USER_2, LOW);
    digitalWrite(BDPIN_LED_USER_1, LOW);
  }
  delay(100);
}
```

## Result

[![](https://img.youtube.com/vi/z2AbTL7R6rg/0.jpg)](https://youtu.be/z2AbTL7R6rg?list=PLRG6WP3c31_VTd-u90LVXaT1B8NMjCSoj)

