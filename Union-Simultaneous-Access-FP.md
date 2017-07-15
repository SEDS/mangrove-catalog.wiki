*[[FP Catalog Root|Home]]*

**Warning:** Memory leak

**Description:** Memory is allocated to one union member and freed through a different member.

**Tools:** Tool B

**Frequency:** 250

**CWEs:** 476, 590, 690, 761, 762

**Flow variants:** 34

**Code sample:** [union-simultaneous-access.cpp](../tree/master/union-simultaneous-access/union-simultaneous-access.cpp)