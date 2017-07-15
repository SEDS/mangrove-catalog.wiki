*[[FP Catalog Root|Home]] > [[Predictable Conditional|Predictable Conditional FP]]*

**Warning:** Memory leak

**Description:** Memory is allocated dynamically (outside the conditional), and the memory is freed in the `if` body of a conditional that tests a global variable.

**Tools:** Tool A, Tool B

**Frequency:**

Tool | Frequency
--- | ---
Tool A | 269
Tool B | x

**CWEs:** 122, 457, 690, 761, (correction: CWEs 476 and 762 not flagged for Tool A)

**Tool A distribution<sup>1</sup>:**

CWE | Potential instances | Frequency (95% confidence)
--- | --- | ---
122 | 32 | 12\*
457 | 352 | 99
690 | 72 | 68
761 | 96 | 90
***Total*** | ***552*** | ***269***

<sup>1</sup>"Potential instances" gives the number of memory leak warnings in the particular CWE. We did not verify each instance, but we used the [binomial approximation method](https://en.wikipedia.org/wiki/Binomial_proportion_confidence_interval#Clopper-Pearson_interval) and rule of three from statistics to obtain a 95% confidence interval. "Frequency" gives the lower bound of the number of instances that are actually false positives.

\*Represents an exact value (we sampled all instances).


**Flow variants:** 5, 7, 10, 14 (specific to these flow variants)

**Code sample:** [conditional-mem-leak.c](../tree/master/conditional-mem-leak/conditional-mem-leak.c)

### Changes

#### [Original](../tree/master/conditional-mem-leak/conditional-mem-leak.c)

SCA tool | Outcome of change
--- | ---
Tool C | no FP
Tool B | FP
Tool A | FP


#### [Change 1: `const` global variable](../tree/master/conditional-mem-leak/conditional-mem-leak_01.c)

Change: Made global variable `const`

SCA tool | Outcome of change
--- | ---
Tool C | no FP
Tool B | ***no FP***
Tool A | ***no FP***
