*[[FP Catalog Root|Home]] > [[Operation Through Alias|Operation Through Alias FP]]*

**Warning:** Stored value is never read

**Description:** A character array is allocated on the stack and read through a reference to a pointer. Juliet presents this FP pattern both with and without pointers. Both approaches give FPs.

**Tools:** Tool B (Tool A flags some variants)

**Frequency:** 1,029

**CWEs:** 476, 563, 588, 665, 675, 680, 690, 762, 773, 775

**Flow variants:** 33

**Code sample:** [ref-ptr-read.cpp](../tree/master/ref-ptr-read/ref-ptr-read.cpp)

### Changes

#### [Original](../tree/master/ref-ptr-read/ref-ptr-read.cpp)

SCA tool | Outcome of change
--- | ---
Tool C | no FP
Tool B | FP
Tool A | no FP


#### [Change 1: Integer data allocated on stack](../tree/master/ref-ptr-read/ref-ptr-read_01.cpp)

SCA tool | Outcome of change
--- | ---
Tool C | no FP
Tool B | FP
Tool A | ***FP***


#### [Change 2: Integer data allocated on heap](../tree/master/ref-ptr-read/ref-ptr-read_02.cpp)

It seems that the FP is no longer flagged because the variable is now read
through the `delete data` operation, so Tool B thinks the value in `data` is
now read.

SCA tool | Outcome of change
--- | ---
Tool C | no FP
Tool B | ***no FP***
Tool A | no FP