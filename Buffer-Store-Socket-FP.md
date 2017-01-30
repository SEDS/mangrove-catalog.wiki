*[[FP Catalog Root|Home]] > [[Buffer Store|Buffer Store FP]]*

**Warning:** Tainted buffer access

**Description:** Data is read from a socket and written to a buffer. Afterwards, a null character is appended to the end of the data.

**Extent:** False for all input

**Tools:** Tool C

**CWEs:** 666

**Flow variants:** 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 12, 14, 15, 16, 17, 18 (not specific to any flow variant)

**Code sample:** [buffer-store-socket.c](../tree/master/false-positive-catalog/buffer-store-socket/buffer-store-socket.c)

**Note:** We experimentally verified that when the message to be received is larger than the size of the buffer, `recv()` returns the length of the message *read into the buffer* (in bytes), not the length of the *entire* message.

### Changes

#### Original

SCA tool | Tool result
--- | ---
Tool C | FP
Tool B | no FP
Tool A | no FP


#### [Change 1: Limit socket message size based on buffer size alone](../tree/master/false-positive-catalog/buffer-store-socket/buffer-store-socket_01.c)

SCA tool | Outcome of change
--- | ---
Tool C | ***no FP***
Tool B | no FP
Tool A | no FP


#### [Change 2: Add check to be sure index is within bounds](../tree/master/false-positive-catalog/buffer-store-socket/buffer-store-socket_02.c)

SCA tool | Outcome of change
--- | ---
Tool C | ***no FP***
Tool B | no FP
Tool A | no FP