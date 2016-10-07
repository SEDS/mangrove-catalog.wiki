*[[FP Catalog Root|FP Catalog]] > [[Buffer Store|Buffer Store FP]]*

**Warning:** Tainted buffer access

**Description:** Data is read from the user through `fgets` and written to the buffer. Afterwards, the newline character appended to the buffer by `fgets` is replaced with a null character.

**Extent:** False for all input

**Tools:** Static Code Analysis Tool

**CWEs:** 761

**Flow variants:** 4, 6, 9, 11, 13, 14, 15, 17, 18, 22, 31, 32, 33, 41, 44, 52, 53, 63, 64, 67, 68, 82... (not specific to any flow variant)

**Code sample:** [buffer-store-fgets.c](../tree/master/buffer-store-fgets/buffer-store-fgets.c)