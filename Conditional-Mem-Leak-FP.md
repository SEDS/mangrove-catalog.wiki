*[[FP Catalog Root|FP Catalog]] > [[Predictable Conditional|Predictable Conditional FP]]*

**Warning:** Memory leak

**Description:** Memory is allocated dynamically (outside the conditional), and the memory is freed in the `if` body of a conditional that tests a global variable.

**Tools:** Static Code Analysis Tool, Static Code Analysis Tool

**CWEs:** 476, 690, 761, 762

**Flow variants:** 5, 7, 10, 14 (specific to these flow variants)

**Code sample:** [conditional-mem-leak.c](../tree/master/conditional-mem-leak/conditional-mem-leak.c)