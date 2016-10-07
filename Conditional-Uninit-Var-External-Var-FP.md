*[[FP Catalog Root|FP Catalog]] > [[Predictable Conditional|Predictable Conditional FP]] > [[Externally Defined Symbols|Externally Defined Symbols FP]]*

**Warning:** Uninitialized variable / undefined pointer dereference

**Description:** A variable `v` is initialized in the `if` body of a conditional that tests a const variable (that evaluates to true) defined externally, and `v` is accessed later outside the `if` statement.

**Tools:** Static Code Analysis Tool, Static Code Analysis Tool

**CWEs:** 588, 590, many others...

**Flow variants:** 9, 13

**Code sample:** [conditional-uninit-var-external-var.cpp](../tree/master/conditional-uninit-var-external-var/conditional-uninit-var-external-var.cpp)