*[[FP Catalog Root|FP Catalog]] > [[Operation Through Alias|Operation Through Alias FP]]*

**Warning:** Stored value is never read

**Description:** A character array is allocated on the stack and read through a reference to a pointer. Juliet presents this FP pattern both with and without pointers. Both approaches give FPs.

**Extent:** Medium

**Tools:** Static Code Analysis Tool (some variants), Static Code Analysis Tool

**CWEs:** 476, 563, 588, 665, 675, 680, 690, 762, 773, 775

**Flow variants:** 33

**Code sample:** [ref-ptr-read.cpp](../tree/master/ref-ptr-read/ref-ptr-read.cpp)