- The set of possible events differs for the various protocols to be described
and will be defined separately for each protocol.
- When a frame arrives at the receiver, the checksum is recomputed.
- If the checksum in the frame is incorrect (i.e., there was a transmission error), the data
link layer is so informed (event = cksum_err). If the inbound frame arrived
undamaged, the data link layer is also informed (event = frame_arrival) so that it
can acquire the frame for inspection using from_physical layer.