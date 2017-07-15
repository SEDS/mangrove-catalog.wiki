*[[FP Catalog Root|Home]] > [[Operation Through Alias|Operation Through Alias FP]]*

**Warning:** Memory leak

**Description:** A pointer is allocated memory, and it is freed through a 
different pointer of the same name in a subscope. (By *subscope*, we mean a 
block after the memory allocation in which the variable that has been allocated 
memory is still visible.)

**Tools:** Tool A

**Frequency:** 68

**Tool A distribution:**

CWE | Potential instances | Frequency\*
--- | --- | ---
122 | 59 | 56
761 | 24 | 12
***Total*** | ***83*** | ***68***

\*We sampled all instances to obtain an exact value.

**CWEs:** 122, 761

**Flow variants:** 32 (specific to this flow variant)

**Code sample:** [subscope-leak.cpp](../tree/master/subscope-leak/subscope-leak.cpp)