*[[FP Catalog Root|FP Catalog]] > [[Lack of Specificity|Lack of Specificity FP]]*

**Misleading warning:** Dereferencing pointer after it is deallocated / released

**Actual problem:** Pointer is *assigned to another variable* after it is deallocated / released. The pointer itself is never dereferenced, although another variable on the same line *is* dereferenced. This could further obscure the root problem to the developer.

**Tools:** Static Code Analysis Tool

**CWEs:** 415 (200 instances total)

**Flow variants:** 32, 66, 74

**Code sample:** [dereference-non-ptr.c](../tree/master/lack-of-specificity/dereference-non-ptr/dereference-non-ptr.c)