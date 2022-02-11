Sorted by priority (top is high priority)


- don't use the i2c receiver gate:
    - use MCP2120 and simple irda receiver : need check hardware setup.
    - Or use a real robitronic gate, ezlap, connected in uart, new USB look like it's just old uart with USB converter (ftdi/cp2102/..)


- don't use ESP8266 / ESP32:

     use SAMD21 + ESP01 ( with i2c connection or direct Serial ?)

     use that function to add computer connection (serial).

- Add rfid (kyosho like) tag
     MLX90121 + 328p, need to update my RF/electronic knowledge :-D
     really cheap ISO15693 RFID tag for each ID
     id example: E007000012C080
- Add sound/noice

     use YX5300 or something like this (another uC connected by i2c)
- (re)Add zround protocol?
     
     As webui will not save history (maybe yes, but need to find a way...), zround (Next Level Timing Software) could add statistic/history etc..

- Add i2c to KNX ( specific for my need :-D)

     