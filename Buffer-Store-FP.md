*[[FP Catalog Root|Home]] > Buffer Store*

**Common structure:** Data is written into a buffer, and the amount of data written is limited by taking into account both (1) the size of the buffer and (2) the amount of space already used in the buffer. (Beyond this, exact details vary between variations.)

**Common warning:** Tainted buffer access

**Extent:** False for all input

### FP Patterns

* [[Buffer store fgets|Buffer Store Fgets FP]]
* [[Buffer store socket|Buffer Store Socket FP]]
* [[Buffer store strncat|Buffer Store Strncat FP]]