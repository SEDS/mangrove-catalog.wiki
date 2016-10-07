*[[FP Catalog Root|FP Catalog]] > [[Predictable Conditional|Predictable Conditional FP]]*

**Warning:** Uninitialized variable

**Description:** An uninitialized variable `v` is set to a value inside the `if` body of a conditional with a global variable that always evaluates to true, and `v` is used later.

**Tools:** Static Code Analysis Tool, Static Code Analysis Tool

**CWEs:** 476, 588, ...

**Flow variants:** 5, 7, 10, 14 (specific to these flow variants)

**Code sample:** [conditional-uninit-var.c](../tree/master/conditional-uninit-var/conditional-uninit-var.c)