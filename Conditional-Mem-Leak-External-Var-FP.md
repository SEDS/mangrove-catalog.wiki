*[[FP Catalog Root|Home]] > [[Predictable Conditional|Predictable Conditional FP]] > [[Externally Defined Symbols|Externally Defined Symbols FP]]*

**Warning:** Memory leak

**Description:** A pointer is allocated memory on the heap (outside the conditional), and the memory is freed in the `if` body of a conditional that tests a `const` global variable defined externally.

**Tools:** Tool A, Tool B

**CWEs:** 690, 761, 762

**Flow variants:** 9, 13

**Code sample:** [conditional-mem-leak-external-var.c](../tree/master/false-positive-catalog/conditional-mem-leak-external-var/conditional-mem-leak-external-var.c)