*[[FP Catalog Root|FP Catalog]] > [[Predictable Conditional|Predictable Conditional FP]] > [[Externally Defined Symbols|Externally Defined Symbols FP]]*

**Warning:** Uninitialized variable / undefined pointer dereference

**Description:** An object is allocated in the `if` body of a conditional with a boolean function, and the object is accessed later.

**Tools:** Static Code Analysis Tool, Static Code Analysis Tool

**CWEs:** 588, many others...

**Flow variants:** 11

**Code sample:** [conditional-uninit-var-external-function.cpp](../tree/master/conditional-uninit-var-external-function/conditional-uninit-var-external-function.cpp)