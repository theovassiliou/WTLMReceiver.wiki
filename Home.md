# Welcome to the WTLMReceiver wiki!

The WTLMReceiver decodes messages received from a TS-FT002 ultrasonic water level sonic. 

The sensor transmits depth and temprature readings to display via an 433 MHz rf link. 

The a logical 0 is transmitted as a 480us high followed by a 480us low level. 

     +----+    +
     |    |    |
     |    |    |  is a 0
     +    +----+
      480us
The pulse length is therefore 480us. 

The a logical 1 is transmitted as a 480us high followed by a 960us low level. 

     +----+        +
     |    |        |
     |    |        |  is a 1
     +    +--------+
      480us  960 us

The protocol consists of 9 bytes organized in nibbles. Beware that the bits are received LSB first, so first each nibble has to be converted MSB first. The values below are all shown after this bitswap.

## Overall message structure
The overall structure is shown in the following diagramm.

                                                 LOW-BAT?  TRAN
    SYNL SYNH SCOL SCOH DEV  DEV  D_M  D_H  D_LH XXXX T_L  CYC? T_M  T_H  0000 0000 CRC1 CRC2
    1010 1111           0001 0001                1000      XXXX           0000 0000
    --0-+--1-+--2-+--3-+--4-+--5-+--6-+--7-+--8-+--9-+-10-+-11-+-12-+-13-+-14-+-15-+-16-+-17-+ 

In different discussions ([Arduino](https://forum.arduino.cc/index.php?topic=241157.0) or [Freetronics](http://forum.freetronics.com/viewtopic.php?t=3210)) a slightly different structure has been presented. However, as for 10/2018 the encoding seems to have changed.

The meaning of each nibble is as follows:

     | Nibble No | Name   | Value (Fix / Variable)| Comment                                                        |
     +++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
     |    0      | SYNL   | 1010 fix              | The low nibble of the SYNC Byte                                |
     |    1      | SYNH   | 1111 fix              | The high nibble of the SYNC Byte                               |
     |    2      | SCOL   | xxxx variable         | The low  nibble of the SERIAL Byte                             |
     |    3      | SCOH   | xxxx variable         | The high nibble of the SERIAL Byte                             |
     |    4      | DEVL   | 0001 fix              | The low  nibble of the DEVICE ID Byte                          |
     |    5      | DEVH   | 0001 fix              | The high nibble of the DEVICE ID Byte                          |
     |    6      | D_M    | xxxx variable         | The middle nibble of the DEPTH reading                         |
     |    7      | D_L    | xxxx variable         | The low nibble of the DEPTH reading                            |
     |    8      | D_H    | xxxx variable         | The high nibble of the DEPTH reading                           |
     |    9      | LBAT   | xxxx variable         | Indicates battery status. Encoding unknown                     |
     |   10      | T_L    | xxxx variable         | The low nibble of the TEMP reading                             |
     |   11      | CYC    | xxxx variable         | Indicates the transmission frequency status. Encoding unknown  |
     |   12      | T_M    | xxxx variable         | The middle nibble of the TEMP reading                          |
     |   13      | T_H    | xxxx variable         | The middle nibble of the TEMP reading                          |
     |   14      | UNUSED | 0000 fix              | currently unused                                               |
     |   15      | UNUSED | 0000 fix              | currently unused                                               |
     |   16      | CRC_L  | xxxx variable         | The low nibble of the CRC                                      |
     |   17      | CRC_H  | xxxx variable         | The high nibble of the CRC                                     |

## Some notes on the meanings of the different values
* SERIAL BYTE: The SERIAL BYTE is randomly generated after a longer period of no battery at the sensor
* DEPTH reading: The DEPTH reading consist of 2 Bytes (3 nibble to me more precise, and the fourth always 0x0) and contains the measured distance from the sensor in cm. The maximum distance is 15m or 1500cm. Values >= 1500 cm are indicated as 0x05DC. 
* LBAT: While it is assumed that the LBAT nibble indicates the battery level, I couldn't find a concrete encoding yet. 
* TEMP reading: The sensor measures the temperatur and transmits is as three nibbles. To decode the temperature the constructed hex value convert to int and then the temperatur Temp=(Value-400)/10
* CYC: Indicates how often the sensor is transimitting it readings
* CRC: CRC is calculated by XORing Byte[0] to Byte[7] and can be used to check validity of the received message 
 
