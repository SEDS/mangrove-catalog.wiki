*[[FP Catalog Root|Home]]*

**Warning:** Useless assignment

**Description:** A string is allocated, initialized, and passed to a helper function. The helper function (1) saves the initial length of the string to a variable, (2) modifies the string (using `fgets` in the example below), and (3) saves the new length to the same variable.

**Extent:** False for some input

**Tools:** Tool C

**CWEs:** 761

**Flow variants:** 42

**Code sample:** [array-resize.c](../tree/master/false-positive-catalog/array-resize/array-resize.c)

### Changes

#### [Original](../tree/master/false-positive-catalog/array-resize/array-resize.c)

If the array is initialized *outside* the helper function, apparently Tool C cannot reason about the string length and assumes the worst possible length (`SIZE-1`). For this maximum length (and *only* for this length) the warning is a true positive. However, for some input (indeed all legal input with any other length) the warning is false. One could argue that this warning ("useless assignment") is justifiable only if the warning is true *for all input*. No harm is done in the cases where the warning is true (unlike for a more serious warning, like "buffer overrun"). **In this pattern, though, some input causes the assignment *not* to be useless, so I argue that this entire pattern is a false positive.**

SCA tool | Outcome of change
--- | ---
Tool C | FP
Tool B | no FP
Tool A | no FP

#### [Change 1: Allocate and initialize array inside helper function](../tree/master/false-positive-catalog/array-resize/array-resize_01.c)

Apparently, if the array is initialized *inside* the helper function, Tool C can reason that the length will not cause any issue, so no warning is flagged.

SCA tool | Outcome of change
--- | ---
Tool C | ***no FP***
Tool B | no FP
Tool A | no FP

#### [Change 2: Initialize array to string of max length inside helper function](../tree/master/false-positive-catalog/array-resize/array-resize_02.c)

If the array is initialized inside the function with a string of maximum length (`SIZE-1`), the issue does exist, and Tool C flags a warning (thus a *true positive*).

SCA tool | Outcome of change
--- | ---
Tool C | ***TP warning***
Tool B | no warning
Tool A | no warning