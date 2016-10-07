*[[FP Catalog Root|FP Catalog]] > [[Predictable Conditional|Predictable Conditional FP]] > [[Externally Defined Symbols|Externally Defined Symbols FP]]*

**Warning:** undefined pointer dereference (some variants may have other warnings)

**Description:** An externally-defined function is called between reads of a global variable that is used in conditions. Control flow occurs through the conditions such that the SCA tool error is impossible, but the tool assumes the externally-defined function modifies the global variable so that the error occurs.

**Extent:** Low

**Tools:** Static Code Analysis Tool

**CWEs:** 476

**Flow variants:** 7, 14

**Code sample:** [intermediate-function-call.c](../tree/master/intermediate-function-call/intermediate-function-call.c)