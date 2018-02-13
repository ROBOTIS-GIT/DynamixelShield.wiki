# Arduino Pin Map

|Pin|Description|etc|
|:-:|:-:|:-:|
|0|DXL PORT RX||
|1|DXL PORT TX||
|7|UART RX|SoftwareSerial|
|8|UART TX|SoftwareSerial|

#### CAUTION
- If you are using a board with 0 and 1 pins connected to the programming port(like UNO, Mega, etc...), you must use Programming or Dynamixel by using the UART SW (SW_2) switch.
- If you are using a board that does not support SoftwareSerial(like SAMD, etc..), you cannot use pins 7 and 8 for UART purposes.
