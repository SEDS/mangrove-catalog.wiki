*[[FP Catalog Root|Home]]*

**Warning:** Memory leak

**Description:** Memory is allocated to one union member and freed through a different member.

**Tools:** Tool B

**CWEs:** 476 (1 instance), 590 (34 instances), 690 (36 instances), 761 (24 instances), 762 (218 instances)

**Flow variants:** 34

**Code sample:** [union-simultaneous-access.cpp](../tree/master/false-positive-catalog/union-simultaneous-access/union-simultaneous-access.cpp)