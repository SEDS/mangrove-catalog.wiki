This page catalogs the false positive structures we have identified while
running static code analysis tools over the 
[Juliet test suite v 1.2](https://samate.nist.gov/SRD/around.php#juliet_documents). 
We have not sampled every warning from every tool, so this catalog may grow and
its hierarchy may change.

The pages in the catalog include links to reduced code examples from the
[code repository](https://github.com/SEDS/mangrove-catalog/tree/master). 
These code snippets are derived from the Juliet test suite unless otherwise noted.

## Current Toolset

We have removed the tool names in accordance with our agreements with the tools vendors.

Tool name | Tool type
--- | ---
Tool A | Open source
Tool B | Open source
Tool C | Commercial

## False Positive Pattern Hierarchy

* [[Alloc using external size|Alloc Using External Size FP]]
* [[Array input conditional|Array Input Conditional FP]]
* [[Array resize|Array Resize FP]]
* [[Buffer store|Buffer Store FP]]
* [[Buffer underflow usage|Buffer Underflow Usage FP]]
* [[Clear list|Clear List FP]]
* [[File close virtual method|File Close Virtual Method FP]]
* [[List overrun|List Overrun FP]]
* [[Null array access|Null array access FP]]
* [[Operation through alias|Operation Through Alias FP]]
* [[Predictable conditional|Predictable Conditional FP]]
* [[Return local param|Return Local Param FP]]
* [[Sscanf uninit var|Sscanf Uninit Var FP]]
* [[Union simultaneous access|Union Simultaneous Access FP]]
* [[Loop flag|Loop Flag FP]]\*
* [[Conditional invariant|Conditional Invariant FP]]\*
* [[One-step allocation initialization|One step Allocation Initialization FP]]\*
* [[Lack of specificity|Lack of Specificity FP]] - true positives with error messages that are misleading, slightly incorrect, or lacking specific details to easily locate the problem (experimental).

\*FP patterns with asterisks indicate that we came across these patterns on our own (not through Juliet).

We are not sure how to characterize the following structures:

* [[No alloc check|No Alloc Check FP]]

## Visual Hierarchy

![FP Hierarchy Graph](https://github.com/SEDS/mangrove-catalog/blob/master/fp-graph.png)

## Catalog Attributes

Here is a description of the attributes commonly found throughout the false
positive catalog. Not all patterns have each attribute.

**Warning** = False warning from the static code analysis tool (a condensed 
warning is used on the wiki -- see the code examples for verbatim warning messages).

**Tools** = List of static code analysis tools that generate this false positive pattern.

**Frequency** = The number of occurrences of the false positive pattern in the
Juliet test suite. Since we performed sampling for some high-frequency patterns
and did not exhaustively check all warnings, this number is the 95% confidence
lower bound (*e.g.*, if the frequency is *x*, we are 95% sure that there are at
least *x* number of instances of this false positive pattern in the Juliet test
suite).

**CWEs** = List of CWE numbers in Juliet where we observed this false positive
structure. List may end in `...` if not exhaustive (i.e. we came across other
instances but did not record them at the time). We are working towards making
these lists complete.

**Flow variants** = Flow variants in Juliet where this false positive occurs.

**Extent** = Description of what input(s) cause the warning to be false (e.g. 
warning false for *all* input? Only some inputs?)

**Changes** = Description and outcome of various *changes* performed on the
original false positive code structure, with the expectation that a change might
alter the result from the static code analysis tool. The purpose of "changes" is
to more closely identify what is causing the false positive. Each change is
numbered arbitrarily and described with a brief phrase. Each change is performed
independently against the *original code*.