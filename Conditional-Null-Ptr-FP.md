*[[FP Catalog Root|FP Catalog]] > [[Predictable Conditional|Predictable Conditional FP]]*

**Warning:** Possible null pointer dereference

**Description:** A null variable `v` is set to a value inside the `if` body of a conditional with a global variable that always evaluates to true, and `v` is used later.

**Tools:** Static Code Analysis Tool, Static Code Analysis Tool

**CWEs:** 122, 590, 843, ...

**Flow variants:** 5, 7, 10, 14

**Example application:** [conditional-null-ptr_application](https://github.com/SEDS/mangrove-catalogue/tree/master/conditional-null-ptr_application)

**Code sample:** [conditional-null-ptr.c](../tree/master/conditional-null-ptr/conditional-null-ptr.c)