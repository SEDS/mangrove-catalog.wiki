*[[FP Catalog Root|Home]]*

**This FP structure is not found in Juliet to our knowledge, but we encountered it on our own while testing code.**

**Warning:** Memory is allocated but not initialized

**Description:** A variable is allocated on the heap using `new` and initialized in one step using direct initialization, and later the variable is used.

**Tools:** Tool A

**Note:** We tested the structure with the following primitive data types: int, short int, char, float. All data types produced FPs.

**Code sample:** [one-step-allocation-initialization.cpp](../tree/master/false-positive-catalog/one-step-allocation-initialization/one-step-allocation-initialization.cpp)
