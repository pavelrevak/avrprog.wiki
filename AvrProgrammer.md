## Manual for building AVR programmer ##

### Options in connection to computer ###

  * Serial port
  * USB serial driver (FTDI, ..)
  * Bluetooth serial port (SPP)

only attach RxD and TxD to serial port

use voltage level converters if you use different voltages on serial (bluetooth), AVR and programmed device

### SPI for ISP programming ###

connect signals:

|  **avrprog** | **programmed device** |
|:-------------|:----------------------|
|  MOSI        | MISO                  |
|  MISO        | MOSI                  |
|  SCK         | SCK                   |
|  PORTB2      | RESET                 |

[[https://github.com/pavelrevak/avrprog/blob/master/avrprog-schematic.png|alt=schematic]]
[[https://github.com/pavelrevak/avrprog/blob/master/avrprog-bt1.jpg]]
[[https://github.com/pavelrevak/avrprog/blob/master/avrprog-bt2.jpg]]
[[https://github.com/pavelrevak/avrprog/blob/master/avrprog-bt3.jpg]]