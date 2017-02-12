## 개요
보드를 초기화 하고 통신을 통해서 펌웨어를 플래시 메모리에 다운로드 하고 실행하는 역할을 수행한다.

## 개발환경
구분 | 내용
------------ | -------------
지원 OS | Windows, Linux, Mac
컴파일러 | gcc arm 5.4 2016q2

## Memory Map
OpenCR에 사용된 STM32F746은 내부 플래시 메모리가 1024KB이고, 각각의 영역은 아래와 같이  정의 되어 있다. 부트로더는 플래시 메모리에서 가장 아래의 주소에 위치해 있으며 전원 On 및 리셋시에 부트로더가 처음으로 실행이 된다. 

![](https://github.com/ROBOTIS-GIT/ROBOTIS-Documents/blob/master/wiki-images/OpenCR/bootloader_01.png?raw=true)


## Pin 사양

![](https://github.com/ROBOTIS-GIT/ROBOTIS-Documents/blob/master/wiki-images/OpenCR/bootloader_02.png?raw=true)


* USB Port
 - PC와 연결되며 시리얼 포트로 인식함
 - 부트로더를 통해 펌웨어를 다운로드 하기 위한 통신 케이블임

* PUSH SW2
 - 전원 On시 혹은 Reset시에 누르고 있으며 부트로더를 실행시키고 대기함
 - 버튼을 누르지 않으면 부트로더가 실행이 되고 만약 펌웨어가 플래시 메모리에 있으며 펌웨어를 실행하고 그렇지 않으면 부트로더 상태에서 대기함


## Boot Sequence

![](https://github.com/ROBOTIS-GIT/ROBOTIS-Documents/blob/master/wiki-images/OpenCR/bootloader_03.png?raw=true)

보드에 전원이 On되어나 Reset이 되면 부트로더가 실행이 되고, SW2 버튼을 체크해서 눌린 상태라면 그대로 부트로더 상태에서 PC로 부터 명령어를 대기한다. 만약 SW2 버튼이 눌리지 않았다면 플래시 메모리의 펌웨어 영역에 펌웨어가 존재한다면 해당 펌웨어로 점프하여 실행한다. 
 

## 통신 프로토콜 

### MavLink

부트로더에서 펌웨어 다운로드를 위한 통신 프로토콜은 직접 구현해서 독자적인 방식을 사용할 수 도 있지만 MavLink와 같은 범용적인 프로토콜을 사용할 수 도 있다. MavLink는 UAV에서 통신위해 만들어 졌으며 상세 내용은 아래 링크를 참조한다. 

특징으로는 명령어 이름과 파라메터등에 대한 내용을 xml파일로 생성하면 java/c/python등의 코드로 자동으로 각 명령어에 대한 통신 코드를 생성한다. 통신을 위한 CRC 체크나 데이터 파싱같은 작업을 하는 함수를 자동을 만들어 주기때문에 필요한 명령어만 정의를 하고 소스를 생성해서 사용하면 된다. 

또한 다양한 언어로 생성을 해주기 때문에 포팅하기도 용이한 점이 있다. 

[http://qgroundcontrol.org/mavlink/start](http://qgroundcontrol.org/mavlink/start)


### 명령어 구성 

```
<?xml version="1.0"?>
<mavlink>
        <!--<include>common.xml</include>-->
        <!-- NOTE: If the included file already contains a version tag, remove the version tag here, else uncomment to enable. -->
<!--<version>3</version>-->
<enums>
</enums>
<messages>
 <message id="150" name="ACK">
  <description></description>
  <field type="uint8_t"    name="msg_id"></field>
  <field type="uint16_t"   name="err_code"></field>
  <field type="uint8_t"    name="length"></field>
  <field type="uint8_t[16]" name="data"></field>
 </message>
</messages>
      ... 중략 ...
</mavlink>
```

최종 정의된 xml 파일은 github에 추가되어 있다. 

```
https://github.com/ROBOTIS-GIT/OpenCR/blob/master/arduino/opencr_bootloader/common/msg/xml/opencr_msg
```

정의된 xml파일은 MavLink 유틸리티를 통해서 사용하고자 하는 언어의 명령어 코드로 변환을 해서 사용해야 한다. MavLink는 아래 github에서 소스코드를 내려 받는다. 

[https://github.com/mavlink/mavlink/](https://github.com/mavlink/mavlink/)

파이썬으로 작성이 되어 있으며 Python 2.7이상이 필요함으로 설치되어 있지 않다면 추가한다.

```
$ sudo apt-get install python-tk
$ sudo apt-get install python-future
$ python mavgenerate.py
```

MAVLink Generator를 실행시면 GUI 화면이 나오고 XML에 이미 작성한 XML파일을 선택하고 Language에는 C언어를 프로토콜 버전은 1.0으로 설정을 한다. Out에 출력을 위한 폴더이름을 선택하고 Generate를 선택하면 xml파일을 바탕으로 추가한 명령어를 사용 할 수 있는 함수 헤더파일이 생성이 되고, 펌웨어에서 사용하면 된다.

![](https://github.com/ROBOTIS-GIT/ROBOTIS-Documents/blob/master/wiki-images/OpenCR/bootloader_04.png?raw=true)

최종 생성된 통신 코드는 아래와 같다. 

[https://github.com/ROBOTIS-GIT/OpenCR/tree/master/arduino/opencr_bootloader/common/msg/mavlink](https://github.com/ROBOTIS-GIT/OpenCR/tree/master/arduino/opencr_bootloader/common/msg/mavlink)




