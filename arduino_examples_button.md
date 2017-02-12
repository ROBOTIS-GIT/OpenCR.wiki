## Overview
OpenCR 보드에 내장되어 있는 BUTTON 관련 테스트이다.

## Test
OpenCR에는 Push스위치 SW1~2와 Dip 스위치 1~2가 있다. 아두이노 핀번호는 아래와 같이 정의 되어 있음으로 해당 핀의 데이터를 입력 받으면 현재 버튼의 상태를 알 수 있다. 

```
#define BDPIN_DIP_SW_1          26
#define BDPIN_DIP_SW_2          27
#define BDPIN_PUSH_SW_1         34
#define BDPIN_PUSH_SW_2         35
```


버튼 입력 상태를 시리얼로 출력을 하는 코드이다.

```C++
void setup(){
  Serial.begin(115200);

  pinMode(BDPIN_DIP_SW_1, INPUT);
  pinMode(BDPIN_DIP_SW_2, INPUT);
  pinMode(BDPIN_PUSH_SW_1, INPUT);
  pinMode(BDPIN_PUSH_SW_2, INPUT);

}
void loop(){
  int dip_state;
  int push_state;

  dip_state  = digitalRead(BDPIN_DIP_SW_1)<<0;
  dip_state |= digitalRead(BDPIN_DIP_SW_2)<<1;

  push_state  = digitalRead(BDPIN_PUSH_SW_1)<<0;
  push_state |= digitalRead(BDPIN_PUSH_SW_2)<<1;

  Serial.print("dip_state = ");
  Serial.print(dip_state, BIN);

  Serial.print("\tpush_state = ");
  Serial.println(push_state, BIN);


  delay(100);
}
```

## Result

[![](https://img.youtube.com/vi/8RfEmWHOjlQ/0.jpg)](https://www.youtube.com/watch?v=8RfEmWHOjlQ)

