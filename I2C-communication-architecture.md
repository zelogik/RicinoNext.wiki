Controller is master

Sending ping(poll) to every address ie: gateAddress[] = { 21, 22, 23 ....} //that name variable could change in futur...
if the receiver respond with:
   API i2c result send:
   0x83, pong with time, and receiver status.
   0x84, pong with ID data


// - Simple pong: 0x82 | ReceiverAddress | Checksum | State: 1= CONNECTED, 3= RACE... | last delta between RobiTime and offsetTime  0.001s/bit | Serial Buffer percent 0-255 | Loop Time in 1/10 of ms.
// - ID lap data: 0x83 | ReceiverAddress | Checksums | ID 4bytes (reversed) | TIME 4bytes (reversed) | signal Strenght | Signal Hit

...
  receive Byte possible
// 0x8A, start byte
// 0x8F, stop Byte


To complete... (and re-validate the communication protocol)