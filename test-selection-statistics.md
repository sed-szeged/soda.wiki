This tool measures the specified input data and creates the selected statistics from it.

```
Allowed options:
  -h [ --help ]                help message
  -c [ --coverage-data ] arg   input file containing coverage matrix
  -x [ --changes-data ] arg    input file containing change matrix
  -r [ --results-data ] arg    input file containing test execution results
  -o [ --output-dir ] arg      output dir, if specified .dat files will be 
                               generated
  --testcase-coverage          computes only the test case coverage related 
                               statistics
  --function-coverage          computes only the function related statistics
  --changes                    computes ontly the change related statistics
  --fails                      computes only the failed test case related 
                               statistics
  --coverage-result-summary    computes coverage and result summary
  -g [ --globalize ]           globalize selection data
  -f [ --filter-to-coverage ]  filter data to coverage
```