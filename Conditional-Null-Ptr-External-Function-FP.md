*[[FP Catalog Root|Home]] > [[Predictable Conditional|Predictable Conditional FP]] > [[Externally Defined Symbols|Externally Defined Symbols FP]]*

**Warning:** Null pointer dereference

**Description:** A null pointer is initialized in the `if` body of a conditional with a boolean function, and the pointer is dereferenced later. Unlike other FP structures in this category, Tool A still gives a FP if the symbol is defined locally.

**Tools:** Tool A, Tool B

**CWEs:** 590, 843

**Flow variants:** 11 (also 8 for Tool A-only variant--function is defined locally, as done [here](../tree/master/false-positive-catalog/conditional-null-ptr-external-function/conditional-null-ptr-external-function_01.c))

**Code sample:** [conditional-null-ptr-external-function.c](../tree/master/false-positive-catalog/conditional-null-ptr-external-function/conditional-null-ptr-external-function.c)