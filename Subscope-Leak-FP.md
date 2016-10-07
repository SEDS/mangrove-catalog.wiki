*[[FP Catalog Root|FP Catalog]] > [[Operation Through Alias|Operation Through Alias FP]]*

**Warning:** memory leak

**Description:** A pointer is allocated memory, and it is freed through a different pointer of the same name in a subscope.

**Extent:** Low

**Tools:** Static Code Analysis Tool

**Code sample:** [subscope-leak.cpp](../tree/master/subscope-leak/subscope-leak.cpp)