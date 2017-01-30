*[[FP Catalog Root|Home]] > [[Alloc Using External Size|Alloc Using External Size FP]]*

**Warning:** Uninitialized variable

**Description:** The value to determine size of memory allocation is passed from one function to another using a static global variable. The memory is accessed later within the same function. (FP pattern verified to exist when using `int`, `char`, `float`, and `double` data types.)

**Tools:** Tool C

**CWEs:** 680

**Flow variants:** 45, 68 (specific to these flow variants)

**Code sample:** [alloc-using-global-var.c](../tree/master/false-positive-catalog/alloc-using-global-var/alloc-using-global-var.c)


### Changes

#### [Original](../tree/master/false-positive-catalog/alloc-using-global-var/alloc-using-global-var.c)

SCA tool | Tool result
--- | ---
Tool C | FP
Tool B | no FP
Tool A | no FP


#### [Change 1: Assign literal to global variable](../tree/master/false-positive-catalog/alloc-using-global-var/alloc-using-global-var_01.c)

SCA tool | Outcome of change
--- | ---
Tool C | FP
Tool B | no FP
Tool A | no FP


#### [Change 2: Use local variable](../tree/master/false-positive-catalog/alloc-using-global-var/alloc-using-global-var_02.c)

SCA tool | Outcome of change
--- | ---
Tool C | ***no FP***
Tool B | no FP
Tool A | no FP


#### [Change 3: Global variable initialized at global scope](../tree/master/false-positive-catalog/alloc-using-global-var/alloc-using-global-var_03.c)

Even though Tool B flags a FP here, this change introduces a different structure, so this `alloc using global var` structure still applies only to Tool C.

SCA tool | Outcome of change
--- | ---
Tool C | ***no FP***
Tool B | ***FP***
Tool A | no FP

#### [Change 4: Non-static global variable](../tree/master/false-positive-catalog/alloc-using-global-var/alloc-using-global-var_04.c)

SCA tool | Outcome of change
--- | ---
Tool C | FP
Tool B | no FP
Tool A | no FP