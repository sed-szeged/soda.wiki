This tool reduces the given coverage data with specified reduction algorithms. The program reads the parameters from the specified json files.

```
USAGE:
        test-suite-reduction [-h|l|j]
        test-suite-reduction json file path
        test-suite-reduction directory which contains one or more json files

Json configuration file format:
{
        "coverage-data": "coverage file path",
        "results-data": "results file path",
        "iteration": 15,
        "reduction-sizes": [1000, 5000, 10000, 25000, 30000],
        "reduction-method": ["reduction methods"],
        "program-name": "program name",
        "output-dir": "output dir",
        "globalize": true
}
Options:
  -h [ --help ]              Prints help message
  -j [ --create-json-file ]  Creates a sample json file
  -l [ --list-algorithms ]   Lists the reduction algorithms
```