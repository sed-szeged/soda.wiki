## Binary formats
### Coverage matrix

The coverage matrix stores the relation among the test cases and code elements. The binary consist the name of the test cases, the string representation of the code elements and their relation. The relation is a boolean value and represents the fact that a test case covers a code element or not.

Every test cases and code elements have a local identifier in the matrix. 

The matrix representation:
```
                Code elements
               0 1 2 3 4 5 6 7 8 <--- local identifiers
               - - - - - - - - -
           0 | 0 1 1 0 1 0 1 1 0 <--- coverage data
           1 | 1 1 1 0 0 0 1 1 0
Test cases 2 | 1 0 0 1 1 0 1 1 0 
           3 | 1 1 0 0 0 0 0 0 0
           4 | 1 1 0 1 0 1 1 0 0
```