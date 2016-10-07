*[[FP Catalog Root|FP Catalog]]*

**Warning:** Value is garbage/undefined

**Description:** A character array is allocated, the first value is assigned the null char, and then every character in the array (up to its length) is accessed.

**Tools:** Static Code Analysis Tool

**CWEs:** 761

**Flow variants:** widespread (20+)

**Note:** The null character does not necessarily need to be the first item in the array. As long as all items before the null character have been initialized, the FP requirements are met (for some reason the tool flags an error only for some lengths, however, almost arbitrarily).

**Code sample:** [null-array-access.c](../tree/master/null-array-access/null-array-access.c)