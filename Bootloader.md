## Contents

 - [Overview](#개요)
 - [Pre-requisites](#개발환경)
 - [Memory Map](#memory-map)
 - [Pin Specifications](#pin-사양)
 - [Boot Sequence](#boot-sequence)
 - [Communication protocol](#통신-프로토콜)
 - [Update Bootloader](#부트로더-업데이트)


***



## 개요
The bootloader is responsible for initializing the board and downloading and executing the firmware into flash memory.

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

최종 생성된 통신 코드는 아래 링크에서 볼 수 있다. 

[https://github.com/ROBOTIS-GIT/OpenCR/tree/master/arduino/opencr_bootloader/common/msg/mavlink](https://github.com/ROBOTIS-GIT/OpenCR/tree/master/arduino/opencr_bootloader/common/msg/mavlink)

부트로더가 MavLink 프로토콜을 통해서 펌웨어를 다운로드하고 실행하기 위한 추가적인 명령어는 아래와 같다. 

```C++
void cmd_read_version( msg_t *p_msg );
void cmd_read_board_name( msg_t *p_msg );
void cmd_jump_to_fw( msg_t *p_msg );
void cmd_flash_fw_write_packet( msg_t *p_msg );
void cmd_flash_fw_write_begin( msg_t *p_msg );
void cmd_flash_fw_write_end( msg_t *p_msg );
void cmd_flash_fw_write_block( msg_t *p_msg );
void cmd_flash_fw_erase( msg_t *p_msg );
void cmd_flash_fw_verify( msg_t *p_msg );
void cmd_flash_fw_read_block( msg_t *p_msg );
```

### Download Sequence

부트로더의 주요기능은 작성한 펌웨어 파일을 PC에서 전달받아 플래시에 저장하고 저장된 펌웨어를 실행시키는것이다. 다운로드하기위한 순서를 아래와 같이 정리하고, 이를  보면서 필요한 명령어가 무엇인지 절차는 어떻게 진행시켜야 하는지를 확인해 볼 수 있다. 이를 바탕으로 실제 구현을 해 나가면 된다. 

![](https://github.com/ROBOTIS-GIT/ROBOTIS-Documents/blob/master/wiki-images/OpenCR/bootloader_05.png?raw=true)

![](https://github.com/ROBOTIS-GIT/ROBOTIS-Documents/blob/master/wiki-images/OpenCR/bootloader_06.png?raw=true)


### 메세지 처리 

실제로 구현된 코드를 보면 main함수에서는 메세지 처리를 위한 msg_process_vcp()함수를 계속 호출한다. 이함수에서는 USB로 들어오는 데이터가 있으면 msg_recv함수를 호출해서 메세지 파싱을 하고 어떤 명령어가 수신되었을 경우에는 TRUE로 리턴하여 해당 명령어 함수를 호출하게 되어 있다. 

```C++
int main(void)
{
  tTime = millis();
  while(1)
  {
    msg_process_vcp();
  }
}

void msg_process_vcp(void)
{
  BOOL ret;
  uint8_t ch;
  msg_t msg;


  while(vcp_is_available())
  {
    ch = vcp_getch();
    ret = msg_recv( 0, ch, &msg );

    if( ret == TRUE )
    {
      switch( msg.p_msg->msgid )
      {
        case MAVLINK_MSG_ID_READ_VERSION:
          cmd_read_version(&msg);
          break;

        case MAVLINK_MSG_ID_READ_BOARD_NAME:
          cmd_read_board_name(&msg);
          break;

        ... 중략 ...
        
       default:
         cmd_send_error(&msg, ERR_INVALID_CMD);
         break;
      }
    }
  }
}
```

버전을 읽는 함수를 살펴보면  mavlink_msg_read_version_decode()  로 메세지 데이터를 해당 명령의 데이터 구조체로 파싱한다. 파싱된 mav_data에 응답을 보내라는 필드가 활성화 되어 있으면 ACK명령을 통해서 부트로더 버전과 리비전을 보낸다. 

![](https://github.com/ROBOTIS-GIT/ROBOTIS-Documents/blob/master/wiki-images/OpenCR/bootloader_07.png?raw=true)

```C++
void cmd_read_version( msg_t *p_msg )
{
  err_code_t err_code = OK;
  mavlink_ack_t     mav_ack;
  mavlink_read_version_t mav_data;


  mavlink_msg_read_version_decode(p_msg->p_msg, &mav_data);


  if( mav_data.resp == 1 )
  {
    mav_ack.msg_id   = p_msg->p_msg->msgid;
    mav_ack.err_code = err_code;
    mav_ack.data[0] = boot_version;
    mav_ack.data[1] = boot_version>>8;
    mav_ack.data[2] = boot_version>>16;
    mav_ack.data[3] = boot_version>>24;
    mav_ack.data[4] = boot_revision;
    mav_ack.data[5] = boot_revision>>8;
    mav_ack.data[6] = boot_revision>>16;
    mav_ack.data[7] = boot_revision>>24;
    mav_ack.length  = 8;
    resp_ack(p_msg->ch, &mav_ack);
  }
}
```


### 폴더 구조

구분 | 내용
------------ | -------------
bin | 빌드 후에 생성되는 obj파일과 bin파일등을 저장
common->bsp | 보드에 종석적인 기능이 포함됨(LED/BUTTON/USH등)
common->hal | 보드의 하드웨어와 독립적인 함수 폴더
common->lib | 외부 제공 라이브러리나 공용으로 사용 가능한 라이브러리
msg->mavlink | Xml에서 생성한 통신 프로토콜 소스
msg->xml | 명령어를 정의한 xml 파일 저장
src | 부트로더 기능에 필요한 함수들


![](https://github.com/ROBOTIS-GIT/ROBOTIS-Documents/blob/master/wiki-images/OpenCR/bootloader_08.png?raw=true)



## 부트로더 업데이트

OpenCR 보드에 MCU의 DFU 모드를 이용해서 부트로더를 업데이트 할 수 있다. 


### 준비사항
DFU모드로 업데이트 하기위해서는 dfu-util을 설치해야 한다. 

```
$ sudo apt-get install dfu-util
```

### DFU 모드 실행 
OpenCR을 DFU모드로 실행하기 위해서는 boot버튼을 누른상태에서 reset 버튼을 누르면 내장된 부트로더에 의해서 DFU모드로 실행된다.

![](https://github.com/ROBOTIS-GIT/ROBOTIS-Documents/blob/master/wiki-images/OpenCR/bootloader_09.png?raw=true)

### 부트모드 확인
정상적으로 DFU모드로 되어 있는지 확인을 위해서 lsusb를 실행하면 리스트에 DFU 모드 장치가 표시되게 된다.

```
$ lsusb
```

![](https://github.com/ROBOTIS-GIT/ROBOTIS-Documents/blob/master/wiki-images/OpenCR/bootloader_10.png?raw=true)


### 부트로더 업데이트
부트로더를 빌드한 후에 bin파일이 있는 폴더로 이동 후 dfu-util을 이용해서 업데이트 한다.

```
sudo dfu-util -d 0483:df11 -a 0 -s 0x08000000 -D ./opencr_boot.bin
```
![](https://github.com/ROBOTIS-GIT/ROBOTIS-Documents/blob/master/wiki-images/OpenCR/bootloader_11.png?raw=true)








