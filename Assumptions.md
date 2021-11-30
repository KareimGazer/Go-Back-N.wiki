## Assumptions
- we assume that the physical layer, data link layer, and network
layer are independent processes that communicate by passing messages back and
forth.
- machine A wants to send a long stream of data
to machine B, using a reliable, connection-oriented service.
- the case where B also wants to send data to A simultaneously will be considered later.
-  (dropped in Go-Back-N) A is assumed to
have an infinite supply of data ready to send and never has to wait for data to be
produced(This restriction, too, will be dropped later.)
-  machines do not crash. That is, these protocols deal with
communication errors, but not the problems caused by computers crashing and
rebooting.
- We will assume that there exist suitable library procedures
_to_physical_layer_ to send a frame and _from_physical_layer_ to receive a frame.
These procedures compute and append or check the checksum (which is usually
done in hardware) so that **we do not need to worry about it as part of the protocols**
**we develop in this section.**
- In most of the protocols, we assume that the channel is unreliable and loses
entire frames upon occasion.

