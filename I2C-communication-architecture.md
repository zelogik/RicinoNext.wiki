Controller is master

Sending ping(poll) to every address ie: gateAddress[] = { 21, 22, 23 ....} //that name variable could change in futur...
if the receiver respond with:
   API i2c result send:
   0x83, pong with time, and receiver status.
   0x84, pong with ID data



...
  receive Byte possible
// 0x8A, start byte
// 0x8F, stop Byte
// 0x80, ping Byte


To complete...