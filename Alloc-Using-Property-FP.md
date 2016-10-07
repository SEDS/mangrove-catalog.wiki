*[[FP Catalog Root|FP Catalog]] > [[Alloc Using External Size|Alloc Using External Size FP]]*

**Warning:** Uninitialized variable

**Description:** The value to determine size of memory allocation is a private property that is initialized in the class's constructor. (The property is never modified outside the constructor.) The class destructor contains the code that performs memory allocation, initialization, and access.

**Tools:** Static Code Analysis Tool

**CWEs:** 680

**Flow variants:** 83, 84

**Code sample:**
* [AllocUsingProperty.cpp](../tree/master/alloc-using-property/AllocUsingProperty.cpp) - implementation
* [AllocUsingProperty.h](../tree/master/alloc-using-property/AllocUsingProperty.h) - header


### Changes

#### Original

SCA tool | Outcome of change
--- | ---
Static Code Analysis Tool | FP
Static Code Analysis Tool | no FP
Static Code Analysis Tool | no FP


#### Change 1: Property is set in function that performs allocation.

* [AllocUsingProperty_01.cpp](../tree/master/alloc-using-property/AllocUsingProperty_01.cpp)
* [AllocUsingProperty_01.h](../tree/master/alloc-using-property/AllocUsingProperty_01.h)

SCA tool | Outcome of change
--- | ---
Static Code Analysis Tool | ***no FP***
Static Code Analysis Tool | no FP
Static Code Analysis Tool | no FP