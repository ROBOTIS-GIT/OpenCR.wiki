## Overview
OpenCR 보드에 내장되어 있는 BUZZER 관련 테스트이고, 아두이노의 Tone 함수를 이용한다.

## Test
OpenCR에는 BUZZER가 내장되어 있으며, 주파수에 따라 소리가 달라진다.
내장된 BUZZER도 아두이노 핀번호로 매핑되어 있으며, 아두이노 핀번호는 아래와 같다. 아두이노의 Tone 함수가 포팅되어 있어서 해당 함수를 이용해서 BUZZER 사용이 가능하다. 

```
#define BDPIN_BUZZER            31
```

pitches.h 헤더에 정의되어 있는 음계에 따라 멜로디를 출력한다. 아래 코드는 아두이노 IDE에서 기본 제공되는 예제에서 PIN번호만 OpenCR의 BUZZER로 변경한 것이다.

```C++
#include "pitches.h"

// notes in the melody:
int melody[] = {
  NOTE_C4, NOTE_G3, NOTE_G3, NOTE_A3, NOTE_G3, 0, NOTE_B3, NOTE_C4
};

// note durations: 4 = quarter note, 8 = eighth note, etc.:
int noteDurations[] = {
  4, 8, 8, 4, 4, 4, 4, 4
};

void setup() {
  // iterate over the notes of the melody:
  for (int thisNote = 0; thisNote < 8; thisNote++) {

    // to calculate the note duration, take one second
    // divided by the note type.
    //e.g. quarter note = 1000 / 4, eighth note = 1000/8, etc.
    int noteDuration = 1000 / noteDurations[thisNote];
    tone(BDPIN_BUZZER, melody[thisNote], noteDuration);

    // to distinguish the notes, set a minimum time between them.
    // the note's duration + 30% seems to work well:
    int pauseBetweenNotes = noteDuration * 1.30;
    delay(pauseBetweenNotes);
    // stop the tone playing:
    noTone(BDPIN_BUZZER);
  }
}
```

## Result

[![](https://img.youtube.com/vi/gvICseDo0SQ/0.jpg)](https://www.youtube.com/watch?v=gvICseDo0SQ)

