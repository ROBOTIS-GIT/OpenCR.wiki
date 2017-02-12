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

