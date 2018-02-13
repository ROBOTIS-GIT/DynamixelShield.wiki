# Arduino Pin Map

<img src="https://raw.githubusercontent.com/ROBOTIS-GIT/ROBOTIS-Documents/d2e1e3b4076bc111afaf5ac5aa153180a6d618d1/wiki-images/DynamixelShield/Dynamixel_Shield_Pinmap.jpg" width="500">

|Pin|Description|note|
|:-:|:-:|:-:|
|0|HW UART RX||
|1|HW UART TX||
|7|SW UART RX|SoftwareSerial, caution 2|
|8|SW UART TX|SoftwareSerial, caution 2|

|Component|Description|note|
|:-:|:-:|:-:|
|DXL port|TTL, TTL(XL-430), RS485|caution 3|
|Power SW|DXL port power switch||
|UART SW|Upload/DXL select switch|caution 1|


### CAUTION
1. If you are using a board with 0 and 1 pins connected to the programming port(like UNO, Mega, etc...), you must use Programming or Dynamixel by using the UART SW (SW_2) switch.
2. If you are using a board that does not support SoftwareSerial(like SAMD, etc..), you cannot use pins 7 and 8 for UART purposes.
3. TTL, TTL (XL-430) and RS485 connectors are all connected in parallel in one serial.
