*[[FP Catalog Root|Home]] > [[Predictable Conditional|Predictable Conditional FP]]*

**Warning:** Null pointer dereference

**Description:** A null variable `v` is set to a value inside the `if` body of a conditional with a global variable that always evaluates to true, and `v` is used later.

**Tools:** Tool A, Tool B

**Frequency:**

Tool | Frequency
--- | ---
Tool A | 2,007
Tool B | 384

**CWEs:** 121, 122, 124, 126, 127, 590, 843

**Tool A distribution<sup>1</sup>:**

CWE | Potential instances | Frequency (95% confidence)
--- | --- | ---
121 | 48 | 39
122 | 1008 | 913
124 | 336 | 298
126 | 96 | 79
127 | 192 | 172
590 | 540 | 483
843 | 24 | 23
***Total*** | ***2244*** | ***2007***

<sup>1</sup>"Potential instances" gives the number of null pointer dereference warnings in the particular CWE. We did not verify each instance, but we used the rule of three from statistics to perform sampling. "Frequency" gives the lower bound of the number of instances that are actually false positives, using a 95% confidence threshold.

**Flow variants:** 4, 5, 6, 7, 10, 14

**Example application:** [conditional-null-ptr_application](https://github.com/SEDS/mangrove-catalog/tree/master/conditional-null-ptr_application)

**Code sample:** [conditional-null-ptr.c](../tree/master/conditional-null-ptr/conditional-null-ptr.c)