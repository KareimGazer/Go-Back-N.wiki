## Assumptions
- we assume that the physical layer, data link layer, and network
layer are independent processes that communicate by passing messages back and
forth.
- machine A wants to send a long stream of data
to machine B, using a reliable, connection-oriented service.
- the case where B also wants to send data to A simultaneously will be considered later.
-  A is assumed to
have an infinite supply of data ready to send and never has to wait for data to be
produced(This restriction, too, will be dropped later.)
-  machines do not crash. That is, these protocols deal with
communication errors, but not the problems caused by computers crashing and
rebooting.