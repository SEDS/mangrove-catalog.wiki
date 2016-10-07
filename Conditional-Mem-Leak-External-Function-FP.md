*[[FP Catalog Root|FP Catalog]] > [[Predictable Conditional|Predictable-Conditional-FP]] > [[Externally Defined Symbols|Externally Defined Symbols FP]]*

**Warning:** Memory leak

**Description:** Memory is allocated dynamically, and it is deleted in the `if` body of a conditional with boolean function (defined externally) that always evaluates to true.

**Tools:** Static Code Analysis Tool, Static Code Analysis Tool

**CWEs:** 476, 690, 761, 762

**Flow variants:** 11

**Code sample:** [conditional-mem-leak-external-function.cpp](../tree/master/conditional-mem-leak-external-function/conditional-mem-leak-external-function.cpp)