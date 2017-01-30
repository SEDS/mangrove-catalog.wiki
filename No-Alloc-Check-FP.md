*[[FP Catalog Root|Home]]*

## Details

I am not sure whether to characterize this warning as true or false (or at some fuzzy level between true and false). On the one hand, this warning would be true in only exceptional situations. On the other hand, it is difficult (or impossible) to guarantee that the warning is false, because correct execution depends on external factors (e.g. available memory, files in use, etc.).

**Warning:** Null pointer dereference, negative file descriptor

**Description:** A resource is allocated and then used (e.g. dereferenced) *without checking whether the allocation was valid*.

**Tools:** Tool C

**CWEs:** 416, 675, 680, many others... (not specific to any CWE)

**Flow variants:** numerous (not specific to any flow variant)

## Variations

There are several variations of this structure, depending on the type of allocation. For each variation in the table below, we give a code sample, describe the kind of allocator, describe how the resource is used, and provide the Tool C warning message.

Code sample | Allocator | Use | Warning
--- | --- | --- | ---
[no-alloc-check_malloc.c](../tree/master/false-positive-catalog/no-alloc-check/no-alloc-check_malloc.c) | `malloc()` | `free()` | Null pointer dereference
[no-alloc-check_fopen.c](../tree/master/false-positive-catalog/no-alloc-check/no-alloc-check_fopen.c) | `fopen()` | `fclose()` | Null pointer dereference
[no-alloc-check_freopen.c](../tree/master/false-positive-catalog/no-alloc-check/no-alloc-check_freopen.c) | `freopen()` | `fclose()` | Null pointer dereference
[no-alloc-check_open.c](../tree/master/false-positive-catalog/no-alloc-check/no-alloc-check_open.c) | `open()` | `close()` | Negative file descriptor

