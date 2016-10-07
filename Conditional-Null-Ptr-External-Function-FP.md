*[[FP Catalog Root|FP Catalog]] > [[Predictable Conditional|Predictable Conditional FP]] > [[Externally Defined Symbols|Externally Defined Symbols FP]]*

**Warning:** Null pointer dereference

**Description:** A null pointer is initialized in the `if` body of a conditional with a boolean function, and the pointer is dereferenced later. Unlike other FP structures in this category, Static Code Analysis Tool still gives a FP if the symbol is defined locally.

**Tools:** Static Code Analysis Tool, Static Code Analysis Tool

**CWEs:** 590, 843

**Flow variants:** 11 (also 8 for Static Code Analysis Tool-only variant--function is defined locally, as done [here](../tree/master/conditional-null-ptr-external-function/conditional-null-ptr-external-function_01.c))

**Code sample:** [conditional-null-ptr-external-function.c](../tree/master/conditional-null-ptr-external-function/conditional-null-ptr-external-function.c)