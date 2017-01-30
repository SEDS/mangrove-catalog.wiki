*[[FP Catalog Root|Home]]*

**Warning:** Buffer accessed out of bounds

**Description:** A value is stored to a buffer after the buffer is initialized. 
Let *L* be the length of the value that is stored. The buffer's initial value 
is less than *L* - 1 in length.

**Tools:** Tool A

**CWEs:** 127, 134, 190, 194, 195, 197, 226, 367, 369, 400, 517, 617, ...

**Code sample:** [buffer-underflow-usage.c](../tree/master/false-positive-catalog/buffer-underflow-usage/buffer-underflow-usage.c)


### Changes

#### Original

SCA tool | Tool result
--- | ---
Tool C | no FP
Tool B | no FP
Tool A | FP


#### [Change 1: Increase the length of the buffer's initial value to *L* - 1](../tree/master/false-positive-catalog/buffer-underflow-usage/buffer-underflow-usage_01.c)

SCA tool | Outcome of change
--- | ---
Tool C | no FP
Tool B | no FP
Tool A | ***no FP***