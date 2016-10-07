*[[FP Catalog Root|FP Catalog]]*

**Warning:** Buffer overrun

**Description:** A list is initialized with at least one element and passed to another function, where it is accessed. An "access" includes the `front()` and `back()` methods but ***not*** `pop_front()`, `pop_back()`, or `begin()` (these latter methods do not produce a FP).

**Extent:** False only if input list has a nonzero number of items

**Tools:** Static Code Analysis Tool

**CWEs:** 476, 675, 680, 761

**Flow variants:** 73 (specific to this flow variant)

**Note:** Even though it may be helpful for a SCA tool to flag this warning as a *possibility*, it is flagged here as a definite error (that the read on the list *always* results in an overrun).

**Code sample:** [list-overrun.cpp](../tree/master/list-overrun/list-overrun.cpp) - *Note: The code sample here has been simplified from Juliet to a single file. Juliet had the two functions in separate files, but we observed no difference in the SCA tool result in moving everything to one file.*

### Changes

#### [Original](../tree/master/list-overrun/list-overrun.cpp)

SCA tool | Outcome of change
--- | ---
Static Code Analysis Tool | FP
Static Code Analysis Tool | no FP
Static Code Analysis Tool | no FP

#### [Change 1: Push element from within function that reads the list](../tree/master/list-overrun/list-overrun_01.cpp)

SCA tool | Outcome of change
--- | ---
Static Code Analysis Tool | ***no FP***
Static Code Analysis Tool | no FP
Static Code Analysis Tool | no FP