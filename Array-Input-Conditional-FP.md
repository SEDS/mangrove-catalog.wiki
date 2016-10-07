*[[FP Catalog Root|FP Catalog]]*

**Warning:** Unreachable call

**Description:** A character array is allocated and sent to a helper function to be initialized (in this example, initialized with input from the user through `fgets()`). The array is then traversed in a `for` loop and some action is performed if the array contains a character of interest.

**Extent:** False for some input (input decided by user; specifically, input string must contain `S` in order for warning to be false)

**Tools:** Static Code Analysis Tool

**CWEs:** 761

**Flow variants:** 62

**Code sample:** [array-input-conditional.cpp](../tree/master/array-input-conditional/array-input-conditional.cpp) - Note that in Juliet, the helper function is in a different file. We observed no difference in the SCA tool result in moving everything to one file, so we simplified it to one file.

### Changes

Even though the `printf()` call is not reached for *some* inputs, I still argue this to be a FP. For those inputs where the warning *is* true, no harm is done (unlike with a "buffer overrun" situation). Furthermore, the warning itself gives no leeway for different inputs, because it says that the code "will not execute under any circumstances." In our opinion such a strong statement must be considered false for this pattern.

#### [Original](../tree/master/array-input-conditional/array-input-conditional.cpp)

SCA tool | Tool result
--- | ---
Static Code Analysis Tool | FP
Static Code Analysis Tool | no FP
Static Code Analysis Tool | no FP

#### [Change 1: Move `fgets` call to main function](../tree/master/array-input-conditional/array-input-conditional_01.cpp)

This change foregoes the helper function and simplifies the structure, so it is understandable that Static Code Analysis Tool can now reason about the data flow more accurately and not give a FP.

SCA tool | Outcome of change
--- | ---
Static Code Analysis Tool | ***no FP***
Static Code Analysis Tool | no FP
Static Code Analysis Tool | no FP

#### [Change 2: Ignore any data stored to buffer](../tree/master/array-input-conditional/array-input-conditional_02.cpp)

It is unclear why this change causes Static Code Analysis Tool *not* to give a FP.

SCA tool | Outcome of change
--- | ---
Static Code Analysis Tool | ***no FP***
Static Code Analysis Tool | no FP
Static Code Analysis Tool | no FP