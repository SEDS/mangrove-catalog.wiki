*[[FP Catalog Root|Home]] > [[Predictable Conditional|Predictable Conditional FP]] > [[Externally Defined Symbols|Externally Defined Symbols FP]]*

**Warning:** Undefined pointer dereference (some variants may have other warnings)

**Description:** An externally-defined function is invoked between reads of
a global variable that is evaluated in a pair of conditionals. The externally-defined
function must not modify the global variable. Control flow occurs
through the conditionals such that the undefined pointer dereference is
logically impossible. (The analysis tool assumes the externally-defined function
modifies the global variable so that the undefined pointer dereference occurs.)

**Tools:** Tool B

**CWEs:** 476

**Flow variants:** 7, 14

**Code sample:** [intermediate-function-call.c](../tree/master/intermediate-function-call/intermediate-function-call.c)