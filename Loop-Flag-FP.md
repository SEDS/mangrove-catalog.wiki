*[[FP Catalog Root|Home]]*

**This FP structure is not found in Juliet to our knowledge, but we encountered it on our own while testing code.**

**Warning:** Unreachable data flow

**Description:** A function returns within a condition inside a loop. The condition tests a variable that is initialized outside the loop, and it is initialized such that on the first iteration through the loop, the condition will be false. Below the condition, but still inside the loop, the variable is set such that the condition will be true on the next iteration.

**Extent:** Original form: False for some input. Minimized form: False for all input (no input to vary).

**Tools:** Tool C

**Minimized code sample:** [loop-flag.cpp](../tree/master/false-positive-catalog/loop-flag/loop-flag.cpp). (Note the *two* FP warnings.) This is a minimized code snippet taken from one of my course projects (see original code below).

**Original code:** [loop-flag-original.cpp](../tree/master/false-positive-catalog/loop-flag/loop-flag-original.cpp)