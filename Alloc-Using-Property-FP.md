*[[FP Catalog Root|Home]] > [[Alloc Using External Size|Alloc Using External Size FP]]*

**Warning:** Uninitialized variable

**Description:** The value to determine size of memory allocation is a private property that is initialized in the class's constructor. (The property is never modified outside the constructor.) The class destructor contains the code that performs memory allocation, initialization, and access.

**Tools:** Tool C

**CWEs:** 680

**Flow variants:** 83, 84

**Code sample:**
* [alloc-using-property.cpp](../tree/master/false-positive-catalog/alloc-using-property/alloc-using-property.cpp) - implementation
* [alloc-using-property.h](../tree/master/false-positive-catalog/alloc-using-property/alloc-using-property.h) - header


### Changes

#### Original

SCA tool | Outcome of change
--- | ---
Tool C | FP
Tool B | no FP
Tool A | no FP


#### Change 1: Property is set in function that performs allocation.

* [alloc-using-property_01.cpp](../tree/master/false-positive-catalog/alloc-using-property/alloc-using-property_01.cpp)
* [alloc-using-property_01.h](../tree/master/false-positive-catalog/alloc-using-property/alloc-using-property_01.h)

SCA tool | Outcome of change
--- | ---
Tool C | ***no FP***
Tool B | no FP
Tool A | no FP