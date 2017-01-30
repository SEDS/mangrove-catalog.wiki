*[[FP Catalog Root|Home]] > [[Lack of Specificity|Lack of Specificity FP]]*

**Misleading warning**: Assigned value is garbage or undefined

**Actual problem**: Incorrect pointer scaling when accessing an array using a pointer type that is different from the underlying data.

**Tools:** Tool B

**CWEs:** 468

**Flow variants:** widespread (18 different variants)

**Code sample:** [garbage-pointer-scaling.c](../tree/master/false-positive-catalog/lack-of-specificity/garbage-pointer-scaling/garbage-pointer-scaling.c)