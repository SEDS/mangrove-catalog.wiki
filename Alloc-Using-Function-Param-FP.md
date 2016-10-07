*[[FP Catalog Root|FP Catalog]] > [[Alloc Using External Size|Alloc Using External Size FP]]*

**Warning:** Uninitialized variable

**Description:** The value to determine size of memory allocation is passed from one function to another using function parameters. The memory is accessed later within the function that allocates the memory.

**Tools:** Static Code Analysis Tool

**CWEs:** 680

**Flow variants:** 41, 44, 51, 52, 53, 54, 63, 64, 65, 66, 67, 72, 73, 74, 81, 82 (variants 81 and 82 involve virtual methods)

**Code sample:**
* [alloc-using-function-param_a.cpp](../tree/master/alloc-using-function-param/alloc-using-function-param_a.cpp) - main() function
* [alloc-using-function-param_b.cpp](../tree/master/alloc-using-function-param/alloc-using-function-param_b.cpp) - function that allocates memory


### Changes

#### Original

SCA tool | Outcome of change
--- | ---
Static Code Analysis Tool | FP
Static Code Analysis Tool | no FP
Static Code Analysis Tool | no FP


#### Change 1: Main() in same function

* [alloc-using-function-param_01.cpp](../tree/master/alloc-using-function-param/alloc-using-function-param_01.cpp) - both functions combined in one file

It makes no difference whether the two functions are in the same file or in different files.

SCA tool | Outcome of change
--- | ---
Static Code Analysis Tool | FP
Static Code Analysis Tool | no FP
Static Code Analysis Tool | no FP


#### Change 2: Size is set in function that allocates memory

* [alloc-using-function-param_02_a.cpp](../tree/master/alloc-using-function-param/alloc-using-function-param_02_a.cpp) - main() function
* [alloc-using-function-param_02_b.cpp](../tree/master/alloc-using-function-param/alloc-using-function-param_02_b.cpp) - function that allocates memory

SCA tool | Outcome of change
--- | ---
Static Code Analysis Tool | ***no FP***
Static Code Analysis Tool | no FP
Static Code Analysis Tool | no FP


### Other Examples

These structures also give FPs.

* `CWE680_Integer_Overflow_to_Buffer_Overflow__new_rand_74b.cpp` - data is passed using a map
* `CWE680_Integer_Overflow_to_Buffer_Overflow__new_fscanf_73b.cpp` - data is passed using a list
* `CWE680_Integer_Overflow_to_Buffer_Overflow__new_listen_socket_66b.cpp` - data is passed using an array
* `CWE680_Integer_Overflow_to_Buffer_Overflow__new_fgets_67b.cpp` - data is passed using a struct
* `CWE680_Integer_Overflow_to_Buffer_Overflow__new_fgets_64b.cpp` - data is passed using a void pointer
* `CWE680_Integer_Overflow_to_Buffer_Overflow__new_listen_socket_54e.cpp` - data is passed as an integer through a "chain" of multiple functions
* `CWE680_Integer_Overflow_to_Buffer_Overflow__new_fixed_44.cpp` - data is passed using an integer by calling a function pointer