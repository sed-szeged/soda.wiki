## Binary formats
### Coverage matrix

The coverage matrix stores the relation among the test cases and code elements. The binary consist the name of the test cases, the string representation of the code elements and their relation. The relation is a boolean value and represents the fact that a test case covers a code element or not.

Every test case and code element have a local identifier in the matrix. 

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
### Results matrix

The results matrix stores the test execution results for multiple revisions. The revision can be an SVN revision or any other integer number representing multiple versions of the same program. The name of the test cases are stored in the binary. There are two boolean matrices in the binary. One for the execution information and and for the pass/fail results.
Every test case has a local identifier in the binary. This identifier may be different than the one used in the coverage matrix.

The matrix representations:

```
Execution matrix:                |  Pass/Fail matrix: (1 means pass)            
                 Test cases      |                   Test cases
               0 1 2 3 4 5 6 7   |                 0 1 2 3 4 5 6 7
               - - - - - - - -   |                 - - - - - - - -
         12 |  0 1 1 0 1 0 1 1   |           12 |  0 1 0 0 1 0 0 0 
         13 |  0 1 1 1 1 1 1 1   |           13 |  0 1 0 1 0 0 1 1
Revision 14 |  0 1 1 1 1 0 1 1   |  Revision 14 |  0 1 0 0 1 0 1 1
         15 |  1 1 0 0 0 0 0 0   |           15 |  1 1 0 0 0 0 0 0
         16 |  1 1 0 0 1 1 0 0   |           16 |  1 1 0 0 1 0 0 0
```

