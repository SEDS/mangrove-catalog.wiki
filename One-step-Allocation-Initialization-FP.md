*[[FP Catalog Root|FP Catalog]]*

**This FP structure is not found in Juliet to our knowledge, but we encountered it on our own while testing code.**

**Warning:** Memory is allocated but not initialized

**Description:** A variable is allocated on the heap using `new` and initialized in one step using direct initialization, and later the variable is used.

**Tools:** Static Code Analysis Tool

**Note:** We tested the structure with the following primitive data types: int, short int, char, float. All data types produced FPs.

**Code sample:** [one-step-allocation-initialization.cpp](../tree/master/one-step-allocation-initialization/one-step-allocation-initialization.cpp)
