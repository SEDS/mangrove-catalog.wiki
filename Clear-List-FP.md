*[[FP Catalog Root|FP Catalog]]*

**Warning:** Use after free

**Description:** Non-zero integer values are pushed onto a list, and the values are read using an iterator. If any value is zero, the list is cleared during iteration. *Note: Possibly a contrived FP pattern. If the input list contains a 0, then the potential error will become a TP. If it is known that the list does __not__ contain a 0, then there is no reason to perform this check while iterating.*

**Extent:** False only if input does not contain a 0

**Tools:** Static Code Analysis Tool

**CWEs:** 672

**Flow variants:** 2, 3, 4, 5, 6, 9, 10, 13, 14, 15, 18, 42, 44, 62, 66, 67, 74, 81, 82, 83, 84,... probably others (not specific to any flow variant)

**Code sample:** [clear-list.cpp](../tree/master/clear-list/clear-list.cpp)


### Changes

#### [Original](../tree/master/clear-list/clear-list.cpp)

SCA tool | Outcome of change
--- | ---
Static Code Analysis Tool | FP
Static Code Analysis Tool | no FP
Static Code Analysis Tool | no FP


#### [Change 1: No function call to clear the list](../tree/master/clear-list/clear-list_01.cpp)

SCA tool | Outcome of change
--- | ---
Static Code Analysis Tool | ***no FP***
Static Code Analysis Tool | no FP
Static Code Analysis Tool | no FP


### Flawed Code Example

The code below is a flawed version. It contains a "Use after free" error because the list is cleared before being read. Static Code Analysis Tool flags the same warning (but this time a TP). However, neither Static Code Analysis Tool nor Static Code Analysis Tool flag a warning, even though the error is rather obvious. So the fact that the FP pattern above is present for Static Code Analysis Tool and not for some open-source SCA tools is not as negative for Static Code Analysis Tool as initially thought. (In other words, it is *not* that the other tools outsmart Static Code Analysis Tool by catching the true error and avoiding the false positive.)


``` c++
#include <list>
#include <stdio.h>

using namespace std;

int main(void)
{
    list<int> data;
    data.push_back(7);

    list<int> ::iterator i;
    i = data.begin();

    data.clear();

    // ERROR: Attempt to read an element from the list after clearing it.
    // Static Code Analysis Tool TP: Use after free. The memory pointed to by *i was
    //  freed...and is read from here.
    // Static Code Analysis Tool TP: none
    // Static Code Analysis Tool TP: none
    printf("data: %d\n", *i);

    return 0;
}
```