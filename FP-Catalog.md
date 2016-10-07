This page catalogues the false positive structures we have identified while running static code analysis tools over the Juliet Test Suite v 1.2. We have not finished running these tools over all of Juliet, so this catalogue may grow and its hierarchy may change.

**List of abbreviations:**

* FP: false positive
* TP: true positive
* SCA: static code analysis
* CWE: Common Weakness Enumeration ([cwe.mitre.org](https://cwe.mitre.org/))

**Current toolset:**

* Static Code Analysis Tool
* Static Code Analysis Tool
* Static Code Analysis Tool

The pages in the catalogue include links to reduced code examples from the [code repository](https://github.com/SEDS/mangrove-catalogue/tree/master). These code samples are derived from the Juliet Test Suite unless otherwise noted.

### FP Patterns

* [[Predictable conditional|Predictable Conditional FP]]
* [[Operation through alias|Operation Through Alias FP]]
* [[Buffer underflow usage|Buffer Underflow Usage FP]]
* [[Return local param|Return Local Param FP]]
* [[Union simultaneous access|Union Simultaneous Access FP]]
* [[Null array access|Null array access FP]]
* [[Alloc using external size|Alloc Using External Size FP]]
* [[Sscanf uninit var|Sscanf Uninit Var FP]]
* [[List overrun|List Overrun FP]]
* [[Clear list|Clear List FP]]
* [[File close virtual method|File Close Virtual Method FP]]
* [[Buffer store|Buffer Store FP]]
* [[Loop flag|Loop Flag FP]]\*
* [[Array resize|Array Resize FP]]
* [[Array input conditional|Array Input Conditional FP]]
* [[Conditional invariant|Conditional Invariant FP]]
* [[One-step allocation initialization|One step Allocation Initialization FP]]\*
* [[Lack of specificity|Lack of Specificity FP]] - true positives with error messages that are misleading, slightly incorrect, or lacking specific details to easily locate the problem.

\*FP patterns with asterisks indicate that we came across these patterns on our own (not through Juliet).

We are not sure how to characterize the following structures:

* [[No alloc check|No Alloc Check FP]]

### Visual Hierarchy

![FP Hierarchy Graph](https://github.com/SEDS/mangrove-catalogue/blob/master/fp-graph.png)

[Node coloring removed to achieve tool anonymity.]

\*Nodes with asterisks indicate that we came across these FP patterns on our own (not through Juliet).

### Key

Here is a description of the fields commonly found throughout the FP catalogue.

**Warning** = false warning from the static code analysis tool (a condensed warning is used on the wiki -- see the code examples for verbatim warning messages).

**Extent** = description of what input(s) cause the warning to be false (e.g. warning false for *all* input? Only some inputs?)

**Tools** = static code analysis tools where this warning appears.

**CWEs** = List of CWE numbers in Juliet where we observed this FP structure. List may end in `...` if not exhaustive (i.e. we came across other instances but did not record them at the time). We are working towards making these lists complete.

**Flow variants** = Flow variants in Juliet where this FP occurs.

**Changes** = Description and outcome of various *changes* performed on the original FP code structure, with the expectation that a change might alter the SCA tool result. The purpose of "changes" is to more closely identify what is causing the FP. Each change is numbered arbitrarily and described with a brief phrase. Each change is performed independently against the *original code*.