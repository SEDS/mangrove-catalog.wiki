*[[FP Catalog Root|FP Catalog]] > [[Predictable Conditional|Predictable Conditional FP]] > [[Externally Defined Symbols|Externally Defined Symbols FP]] > Externally Defined Functions*

**Common structure:** Externally defined functions used in conditionals that the SCA tool cannot reason with. Notice the resemblance of these structures to those listed in the [Predictable Conditional FP](https://github.com/SEDS/mangrove-catalogue/wiki/Predictable-Conditional-FP). The difference is that with the structures below, defining the symbols *locally* (i.e. within the test case) changes the SCA tool behavior.

### FP Patterns

* [[Conditional null ptr external function|Conditional null ptr external function FP]]
* [[Conditional uninit var external function|Conditional uninit var external function FP]]
* [[Conditional mem leak external function|Conditional mem leak external function FP]]