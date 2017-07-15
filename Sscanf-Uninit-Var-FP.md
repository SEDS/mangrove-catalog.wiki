*[[FP Catalog Root|Home]]*

**Warning:** Uninitialized variable

**Description:** The `sscanf()` C library function is used to read a value from a literal string, and the read *will* succeed given the literal string and the data type(s) being read. The FP is present for decimal integer, hexadecimal integer, char, and float data types, but not for strings. (The input string does not have to be a literal for the warning to be flagged, but a string literal is easiest to confirm the warning to be a FP.)

**Extent:** False for some input

**Tools:** Tool C

**Frequency:** 2

**CWEs:** N/A (flagged in Juliet test case support code)

**Flow variants:** N/A (flagged in Juliet test case support code)

**Other variations:** The Juliet test case support code also contains a `swscanf()` variation of this FP (this variation reads from a wide string instead of an ordinary string).

**Note:** Even though it may be helpful for a SCA tool to flag this warning as a *possibility*, it is flagged here as a definite error (that the variable will *always* be uninitialized) and assigned a high severity in Tool C.

**Code sample:** [sscanf-uninit-var.c](../tree/master/sscanf-uninit-var/sscanf-uninit-var.c) - decimal integer data type example (simplified example from [TutorialsPoint.com](http://www.tutorialspoint.com/c_standard_library/c_function_sscanf.htm))

### Other Examples

The following code from the [C++ online reference](http://www.cplusplus.com/reference/cstdio/sscanf/#example) also gives a FP.

```c++
#include <stdio.h>

int main ()
{
  char sentence []="Rudolph is 12 years old";
  char str [20];
  int i;

  sscanf (sentence,"%s %*s %d",str,&i);

  // Tool C FP: Uninitialized Variable. i was not initialized.
  printf ("%s -> %d\n",str,i);
  
  return 0;
}
```