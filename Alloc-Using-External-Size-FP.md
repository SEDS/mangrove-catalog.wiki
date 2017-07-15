*[[FP Catalog Root|Home]] > Alloc Using External Size*

**Common structure:** Memory is allocated dynamically. The size of memory allocation is determined based on a variable that is initialized outside the function that allocates memory, and the value of this size variable is somehow passed into the function. Inside the function memory is (1) allocated using the size value, (2) initialized by making use of the same size value, and (3) accessed later within the same function that initializes it.

**Common warning:** Uninitialized variable

**Extent:** These patterns are false only for input of "reasonable" size (patterns are true for extreme values, such as negative or very large numbers).

### FP Patterns

* [[Alloc using function param|Alloc Using Function Param FP]]
* [[Alloc using global var|Alloc Using Global Var FP]]
* [[Alloc using property|Alloc Using Property FP]]