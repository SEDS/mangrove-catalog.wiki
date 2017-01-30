*[[FP Catalog Root|Home]]*

**Warning:** Pointer to local array variable returned

**Description:** A function with a pointer parameter returns the pointer to the caller and does not modify it.

**Tools:** Tool A

**CWEs:** 15, 23, 36, 78, 90, 114, 121, 134, 176, 259, 319, 321, 426, 427, 606, 665

**Tool A distribution<sup>1</sup>:**

CWE | Potential instances | Frequency (95% confidence)
--- | --- | ---
15 | 5 | 5\*
23 | 250 | 234 
36 | 250 | 234 
78 | 500 | 479 
90 | 50 | 48  
114 | 60 | 57  
121 | 80 | 77  
134 | 180 | 174 
176 | 3 | 3\*
259 | 6 | 6\*
319 | 12 | 12\*
321 | 10 | 10\*
426 | 20 | 20\*
427 | 50 | 47  
562 | 1 | 0\*
606 | 30 | 30\*
665 | 20 | 20\*
***Total*** | ***1527*** | ***1456***


<sup>1</sup>"Potential instances" gives the number of "pointer to local array variable returned" warnings in the particular CWE. We did not verify each instance, but we used the rule of three from statistics to perform sampling. "Frequency" gives the lower bound of the number of instances that are actually false positives, using a 95% confidence threshold.

\*Represents an exact value (we sampled all instances).

**Flow variants:** 21, 42

**Code sample:** [return-local-param.c](../tree/master/false-positive-catalog/return-local-param/return-local-param.c)