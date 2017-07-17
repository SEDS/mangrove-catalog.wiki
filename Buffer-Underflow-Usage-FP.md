*[[FP Catalog Root|Home]]*

**Warning:** Buffer accessed out of bounds

**Description:** A value is stored to a buffer after the buffer is initialized.
Let *L* be the length of the value that is stored. The buffer must have been
initialized to a value of length less than *L* - 1.

**Tools:** Tool A

**Frequency:** 3,685

**CWEs:** 127, 134, 190, 194, 195, 197, 226, 367, 369, 400, 517, 617, ...

**Code sample:** [buffer-underflow-usage.c](../tree/master/buffer-underflow-usage/buffer-underflow-usage.c)


### Changes

#### Original

SCA tool | Tool result
--- | ---
Tool C | no FP
Tool B | no FP
Tool A | FP


#### [Change 1: Increase the length of the buffer's initial value to *L* - 1](../tree/master/buffer-underflow-usage/buffer-underflow-usage_01.c)

SCA tool | Outcome of change
--- | ---
Tool C | no FP
Tool B | no FP
Tool A | ***no FP***