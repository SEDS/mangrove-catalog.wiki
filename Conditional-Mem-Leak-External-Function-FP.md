*[[FP Catalog Root|Home]] > [[Predictable Conditional|Predictable-Conditional-FP]] > [[Externally Defined Symbols|Externally Defined Symbols FP]]*

**Warning:** Memory leak

**Description:** Memory is allocated dynamically, and it is deleted in the `if` body of a conditional with boolean function (defined externally) that always evaluates to true.

**Tools:** Tool A, Tool B

**CWEs:** 476, 690, 761, 762

**Flow variants:** 11

**Code sample:** [conditional-mem-leak-external-function.cpp](../tree/master/false-positive-catalog/conditional-mem-leak-external-function/conditional-mem-leak-external-function.cpp)