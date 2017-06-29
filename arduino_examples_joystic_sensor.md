## Overview
It is a built-in joystic test on the OpenCR board.

[joystic sensor specification](https://www.dfrobot.com/wiki/index.php/Joystick_Module_For_Arduino_(SKU:DFR0061))

![](https://cafeptthumb-phinf.pstatic.net/MjAxNzAzMDNfMjA2/MDAxNDg4NTI0NTc1NTg2.iPSLtH-op-7deCDmUUXpB8wSthCgvNGwjf2agESo-_8g.2xuF9kYHa0RMdOO7oP2H-A-M4I1gS-k04C3TPV8lP8Mg.PNG.rlaqhrud852/G3151_new.png?type=w740)

Interface Type:Analog

Three axis (X,Y,Z(button))

## Test 
This time, the test to try with Joystic is to get the output value according to the input.
We will look at the X Y Z values ​​that change depending on how we move.
Here's the code below.

```
#define X A0
#define Y A1
#define Z A2
```

It is a code that sequentially turns on and off all the LEDs.

```C++
void setup()
{
  Serial.begin(9600);
}
void loop()
{
  int x,y,z;
  x=analogRead(X);
  y=analogRead(Y);
  z=analogRead(Z);
.
  Serial.print(" X = ");
  Serial.print(x,DEC);

  Serial.print(" Y = ");
  Serial.print(y,DEC);

  Serial.print(" Z = ");
  Serial.println(z,DEC);
  delay(100);
}

```

## Result

[![](https://img.youtube.com/vi/7fOIeFTg7bY/0.jpg)](https://youtu.be/7fOIeFTg7bY?list=PLRG6WP3c31_VTd-u90LVXaT1B8NMjCSoj)