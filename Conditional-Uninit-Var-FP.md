*[[FP Catalog Root|Home]] > [[Predictable Conditional|Predictable Conditional FP]]*

**Warning:** Uninitialized variable

**Description:** An uninitialized variable `v` is set to a value inside the `if` body of a conditional with a global variable that always evaluates to true, and `v` is used later.

**Tools:** Tool A, Tool B

**Frequency:**

Tool | Frequency
--- | ---
Tool A | 1,046
Tool B | x

**CWEs:** 121, 124, 126, 127, 588 *(correction: CWE 476 not flagged for Tool A)*

**Tool A distribution<sup>1</sup>:**

CWE | Potential instances | Frequency (95% confidence)
--- | --- | ---
121 | 624 | 575
124 | 256 | 232
126 | 96 | 85
127 | 160 | 146
588 | 8 | 8\*
***Total*** | ***1136*** | ***1046***

<sup>1</sup>"Potential instances" gives the number of uninitialized variable warnings in the particular CWE. We did not verify each instance, but we used the rule of three from statistics to perform sampling. "Frequency" gives the lower bound of the number of instances that are actually false positives, using a 95% confidence threshold.

\*Represents an exact value (we sampled all instances).

**Flow variants:** 5, 7, 10, 14 (specific to these flow variants)

**Code sample:** [conditional-uninit-var.c](../tree/master/conditional-uninit-var/conditional-uninit-var.c)