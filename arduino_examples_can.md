## API Index

- Structure
  - [can_msg_t](#can_msg_t)

- Functions
  - [canOpen](#canOpen)
  - [canClose](#canClose)
  - [canConfigFilter](#canConfigFilter)

  - [canWrite](#canWrite)
  - [canRead](#canRead)
  - [canAvailable](#canAvailable)

  - [canWriteMsg](#canWriteMsg)
  - [canReadMsg](#canReadMsg)
  - [canAvailableMsg](#canAvailableMsg)

  - [canAttachRxInterrupt](#canAttachRxInterrupt)
  - [canDetachRxInterrupt](#canDetachRxInterrupt)

  - [canGetErrCount](#canGetErrCount)
  - [canGetError](#canGetError)
  - [canGetState](#canGetState)

***
## Structure

### can_msg_t

```c
typedef struct 
{
  uint32_t id;
  uint32_t length;
  uint8_t  data[8];
} can_msg_t;
```
- **id** : Identifier of received message
- **length** : Length of received message data
- **data** : Data of received message

---

## Functions

### canOpen
Enable CAN driver and set parameter for baudrate, message format.

```c
bool canOpen(uint32_t baudrate, uint8_t format);
```
- **parameter**
  - **baudrate** : 

    |baudrate|define|numeric|
    |:-:|:-:|:-:|
    |125K|_DEF_CAN_BAUD_125K|0|
    |250K|_DEF_CAN_BAUD_250K|1|
    |500K|_DEF_CAN_BAUD_500K|2|
    |1M|_DEF_CAN_BAUD_1M|3|

  - **format** : CAN message format

    |format|define|numeric|
    |:-:|:-:|:-:|
    |Standard|_DEF_CAN_STD|0|
    |Extended|_DEF_CAN_EXT|1|

- **return** : if success 1, if not 0

<br>

### canClose
Disable CAN driver

```c
void canClose(void);
```

<br>

### canConfigFilter
Enable Hardware RX FIFO filter and set id/mask(32bit). <br>
(this function use just one filter bank, FIFO)
```c
bool canConfigFilter(uint32_t id, uint32_t mask);
```
- **parameter**
  - **id**     : Identifier to be compared.
  - **mask**   : For each bit, 1 is must match, 0 is don't care. <br>
  (id & mask is limited to 11bit in standard, 29bit in extended)
- **return** : if success 1, if not 0


<br>

### canWrite
Transmit data to CAN bus.
```c
uint32_t canWrite(uint32_t id, uint8_t *p_data, uint32_t length);
```
- **parameter**
  - **id**     : The ID to include in the Message.
  - **data**   : Pointer of 8bit data.
  - **length** : Length of data to transmit. (32bit)
- **return** : Sent length.

<br>

### canRead
Read one byte(received data)
```c
uint8_t canRead(void);
```
- **return** : 1 Byte of received data.

<br>

### canAvailable
Get length of received data(byte). (Max. 128bytes at once)
```c
uint32_t canAvailable(void);
```
- **return** : Length of received data(byte).

<br>

### canWriteMsg
Transmit message to CAN bus.
```c
uint32_t canWriteMsg(can_msg_t *p_msg);
```
- **parameter**
  - **p_msg**  : Pointer of message to transmit. (id, data, length)
- **return** : Sent length(data).

<br>

### canReadMsg
Read one received message.
```c
bool canReadMsg(can_msg_t *p_msg)
```
- **parameter**
  - **p_msg**  : Pointer of message to receive.
- **return** : If msg is NULL 0, if not 1.

<br>

### canAvailableMsg
Get count of received message. (Max. 8 at once)
```c
uint32_t canAvailableMsg(void);
```
- **return** : Count of received message.

<br>

### canAttachRxInterrupt
Attach call function to CAN Rx Interrupt handler. <br>
The message received from the interrupt handler can be used via argument. <br>
When using this function, canReadMsg() can not be used normally.
```c
void canAttachRxInterrupt(void (*handler)(can_msg_t *arg));
```
- **parameter**
  - **arg** : Pointer of received message.

<br>

### canDetachRxInterrupt
Detach call function from CAN Rx Interrupt handler.
```c
void canDetachRxInterrupt(void);
```

<br>

### canGetErrCount
Get count of occurred error.
```c
uint8_t canGetErrCount(void);
```
- **return** : Count of error. (more details, please refer to RM p.1280)

<br>

### canGetError
Get occurred error code.
```c
uint32_t canGetError(void);
```
- **return** : CAN Error code (HAL)

  |value|detail|
  |:-:|:-:|
  |0x00|None|
  |0x01|EWG|
  |0x02|EPV|
  |0x04|BOF|
  |0x08|Stuff|
  |0x10|Form|
  |0x20|Acknowledgement|
  |0x40|Bit recessive|
  |0x80|LEC dominant|
  |0x100|LEC transfer|

<br>

### canGetState
Get current state of CAN.
```c
uint32_t canGetState(void);
```
- **return** : CAN State code (HAL)

  |value|detail|
  |:-:|:-:|
  |0x00|RESET : CAN not yet initialized or disabled|
  |0x01|READY : CAN initialized and ready for use|
  |0x02|TIMEOUT : CAN timeout be occurred|
  |0x03|ERROR : CAN error be occurred|
  |0x04|BUSY : CAN process is ongoing|
  |0x12|BUSY_TX : CAN process is ongoing(Transmitting)|
  |0x22|BUSY_RX : CAN process is ongoing(Receiving)|
  |0x32|BUSY_TX_RX : CAN process is ongoing(Transmitting&Receiving)|
