## 목차

 - [개요](#개요)
 - [개발환경](#개발환경)
 - [사용방법](#사용방법)
 - [사용예](#사용예)
 - [Boot Sequence](#boot-sequence)
 - [통신 프로토콜](#통신-프로토콜)


## 개요 

부트로더와 통신하여 펌웨어를 PC에서 OpenCR보드 플래시의 펌웨어 영역에 다운로드한다. 

## 개발환경

 * 지원 OS
  - Windows
  - Linux
  - Mac
 * 컴파일러(Windows)
  - Qt 5.7
 * 컴파일러(Linux)
  - gcc


## 사용방법

```
opencr_ld <통신포트> <통신속도> <펌웨어 이미지> <펌웨어 실행 유무 [0|1]>
```
 * 통신포트 : 시리얼 포트 이름으로 리눅스의 경우 일반적으로 /dev/ttyACM0이며, OpenCR 연결시 표시되는 시리얼 포트를 확인해야 함.
 * 통신 속도 : 통신하고자 하는 통신속도로 OpenCR 부트로더는 115200bps 로 입력
 * 펌웨어 이미지 : 빌드한 펌웨어 바이너리 이미지로 확장자는 bin이다. 
 * 펌웨어 실행 유무 : 1인경우 펌웨어 다운로드 후에 펌웨어를 실행하게 되고 입력하지 않거나 0인 경우는 다운로드만 수행한다.  


## 사용예

### Linux/Mac
```
$ sudo opencr_ld /dev/ttyACM0 115200 ./opencrfw.bin 1
```

### Windows
```
opencr_ld.exe COM1 115200 ./opencrfw.bin 1
```

### 실행결과

![](https://github.com/ROBOTIS-GIT/ROBOTIS-Documents/blob/master/wiki-images/OpenCR/downloader_01.png?raw=true)



  