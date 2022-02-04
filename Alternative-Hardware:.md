Sorted by priority (top is high priority)


- don't use the i2c receiver gate:

     use MCP2120 and simple irda receiver : need check hardware setup.


- don't use ESP8266 / ESP32:

     use SAMD21 + ESP21 ( with i2c connection or direct Serial ?)


- Add sound/noice

     use YX5300 or something like this (another uC connected by i2c)


- Add i2c to KNX ( specific for my need :-D)

     