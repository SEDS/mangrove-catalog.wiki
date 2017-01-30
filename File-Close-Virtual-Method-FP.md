*[[FP Catalog Root|Home]]*

## Summary

**Warning:** Leak

**(Abbreviated) Description:** A file is opened with `open()` and closed by passing the file descriptor to a virtual method of a class defined in a user-defined namespace. (See below for more details.)

**Extent:** False for all input (no input to vary)

**Tools:** Tool C

**CWEs:** 675, 773

**Flow variants:** 81, 82 (specific to these flow variants). The FP pattern appears once for either flow variant in this CWE.

**Code sample:**

* [client.cpp](../tree/master/false-positive-catalog/file-close-virtual-method/open/client.cpp) - opens the file
* [FileCloser.h](../tree/master/false-positive-catalog/file-close-virtual-method/open/FileCloser.h) - header file for class that closes file
* [FileCloser.cpp](../tree/master/false-positive-catalog/file-close-virtual-method/open/FileCloser.cpp) - implementation file for class that closes file

## Full Description

[See the repo for full description.](https://github.com/SEDS/mangrove-catalog/tree/master/file-close-virtual-method/open) This links to the `open` variation, which is the original structure as found in Juliet. We tested other variations that we came up with ourselves. We posted these variations to different directories [here](https://github.com/SEDS/mangrove-catalog/tree/master/file-close-virtual-method). Most variations do *not* give the FP.

## Other Notes

Neither Tool B nor Tool A flag a flawed version of this pattern (i.e. open a file and do nothing with the file descriptor).