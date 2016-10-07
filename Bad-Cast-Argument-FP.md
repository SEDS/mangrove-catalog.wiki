*[[FP Catalog Root|FP Catalog]] > [[Lack of Specificity|Lack of Specificity FP]]*

**Misleading warning:** Buffer overrun (Static Code Analysis Tool), function argument is uninitialized (Static Code Analysis Tool)

**Actual problem:** Attempted cast to incompatible data type

**Tools:** Static Code Analysis Tool, Static Code Analysis Tool

**CWEs:** 588

**Flow variants:** widespread (23 different variants)

**Code sample:** [bad-cast-argument.cpp](../tree/master/lack-of-specificity/bad-cast-argument/bad-cast-argument.cpp)


### Changes

#### [Original](../tree/master/lack-of-specificity/bad-cast-argument/bad-cast-argument.cpp)

SCA tool | Outcome of change
--- | ---
Static Code Analysis Tool | FP
Static Code Analysis Tool | FP
Static Code Analysis Tool | no FP


#### [Change 1: Corrected the bad cast](../tree/master/lack-of-specificity/bad-cast-argument/bad-cast-argument_01.cpp)

Change: Corrected bad cast by changing the object to be casted to the correct type.

SCA tool | Outcome of change
--- | ---
Static Code Analysis Tool | ***no FP***
Static Code Analysis Tool | ***no FP***
Static Code Analysis Tool | no FP


#### [Change 2: Assigned result of cast to variable](../tree/master/lack-of-specificity/bad-cast-argument/bad-cast-argument_02.cpp)

**Strangely, in this change, Static Code Analysis Tool flags an unrelated "unused value" FP.**

SCA tool | Outcome of change
--- | ---
Static Code Analysis Tool | FP
Static Code Analysis Tool | FP*
Static Code Analysis Tool | no FP

\*With slight variation in the warning message.