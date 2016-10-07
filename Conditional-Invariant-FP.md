*[[FP Catalog Root|FP Catalog]]*

**This FP structure is not found in Juliet to our knowledge, but we encountered it on our own while testing code.**

**Warning:** Null pointer dereference

**Source:** ACE framework

**Description:** An object constructor initializes a pointer property to null and then calls a method. The method enters a series of `if/else` statements, one of whose body dereferences the pointer property. Based on the value assigned to another property in the constructor, though, the block that dereferences the pointer will not be executed.

**Tools:** Static Code Analysis Tool

**Code sample:** 
* [String_Base.cpp](../tree/master/conditional-invariant/String_Base.cpp) - source code where the FP resides
* [String_Base.h](../tree/master/conditional-invariant/String_Base.h) - header file
* [client.cpp](../tree/master/conditional-invariant/client.cpp) - caller program with `main()`

**Note:** There are two independent reasons we consider this structure to be a FP.

1. Based on the initializer list in the constructor, it can be inferred that the code with the FP will not be executed. This list initializes two properties. Based on the value assigned to one property, Static Code Analysis Tool flags the warning. However, if Static Code Analysis Tool also took into account the other property initialized here, Static Code Analysis Tool could reason that the warning is false. **Update:** If the input variable `len` is `SIZE_MAX`, overflow may occur, and this warning may become a TP in the reduced code example. However, it can be argued that in real, practical situations this possibility is unlikely. Besides, the #2 reason below still holds.

2. We believe there to be an invariant in the original, unreduced program such that when `buf_len_` > 0, `rep_` cannot be `null`. After all, `buf_len_` gives the size of memory available, and if it is nonzero, then `rep_` must point to it (and therefore cannot be null). We do not prove this invariant's correctness here, but the invariant is inferred from the documentation in the code.

### Changes


#### [Original (reduced code)](../tree/master/conditional-invariant/String_Base.cpp)

SCA tool | Tool result
--- | ---
Static Code Analysis Tool | FP
Static Code Analysis Tool | no FP
Static Code Analysis Tool | no FP


#### [Change 1: Tighten inequality check](../tree/master/conditional-invariant/String_Base_01.cpp)

This change causes the condition to less likely be satisfied, yet Static Code Analysis Tool can now (correctly) reason that it *will* be satisfied. In this example, it becomes clear that Static Code Analysis Tool actually does take into account the value of the other property initialized in the constructor. The extra variable in the inequality seemed to confuse Static Code Analysis Tool.

Note: Also, if instead we perform an equality check of the property against 0, it becomes clear that Static Code Analysis Tool can understand what value the property was initialized with.

SCA tool | Outcome of change
--- | ---
Static Code Analysis Tool | ***no FP***
Static Code Analysis Tool | no FP
Static Code Analysis Tool | no FP


#### Change 2: Add check for overflow

We added a check for whether `len` is `SIZE_MAX` as the beginning of the method. If so, we set `len` to 0. **This causes the FP to go away.** (Code sample not included.)


#### Change 3: Removing templates

Converting the template code to a `char *` type (without using templates) preserves the FP. (Code sample not included.)