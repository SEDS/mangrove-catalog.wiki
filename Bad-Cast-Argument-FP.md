*[[FP Catalog Root|Home]] > [[Lack of Specificity|Lack of Specificity FP]]*

**Misleading warning:** Buffer overrun (Tool C), function argument is uninitialized (Tool B)

**Actual problem:** Attempted cast to incompatible data type

**Tools:** Tool C, Tool B

**CWEs:** 588

**Flow variants:** widespread (23 different variants)

**Code sample:** [bad-cast-argument.cpp](../tree/master/false-positive-catalog/lack-of-specificity/bad-cast-argument/bad-cast-argument.cpp)


### Changes

#### [Original](../tree/master/false-positive-catalog/lack-of-specificity/bad-cast-argument/bad-cast-argument.cpp)

SCA tool | Outcome of change
--- | ---
Tool C | FP
Tool B | FP
Tool A | no FP


#### [Change 1: Corrected the bad cast](../tree/master/false-positive-catalog/lack-of-specificity/bad-cast-argument/bad-cast-argument_01.cpp)

Change: Corrected bad cast by changing the object to be casted to the correct type.

SCA tool | Outcome of change
--- | ---
Tool C | ***no FP***
Tool B | ***no FP***
Tool A | no FP


#### [Change 2: Assigned result of cast to variable](../tree/master/false-positive-catalog/lack-of-specificity/bad-cast-argument/bad-cast-argument_02.cpp)

**Strangely, in this change, Tool A flags an unrelated "unused value" FP.**

SCA tool | Outcome of change
--- | ---
Tool C | FP
Tool B | FP*
Tool A | no FP

\*With slight variation in the warning message.