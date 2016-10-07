*[[FP Catalog Root|FP Catalog]] > [[Buffer Store|Buffer Store FP]]*

**Warning:** Tainted buffer access

**Description:** Data is read from an environment variable and written to a buffer using `strncat`. 

**Extent:** False for all input

**Tools:** Static Code Analysis Tool

**CWEs:** 761

**Flow variants:** 1, 3, 4, 6, 7, 8, 11, 12, 13, 16, 17, 31, 33, 45, 52, 54, 65, 66, 67, 68, 82... (not specific to any flow variant)

**Code sample:** [buffer-store-strncat.c](../tree/master/buffer-store-strncat/buffer-store-strncat.c)