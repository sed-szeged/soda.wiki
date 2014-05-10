This tool runs measurements on selections of the specified data which are selected by prioritization algorithms.

```
USAGE:
        test-selections [-h|l|j]
        test-selections json file path
        test-selections directory which contains one or more json files

Json configuration file format:
{
        "coverage-data": "coverage file path",
        "results-data": "results file path",
        "changeset": "changeset file path",
        "selection-sizes": [1, 10, 100],
        "prioritization-algorithms": [ "list of prioritization algorithms" ],
        "output-file": "output file name",
        "filter": {
                "revision": {
                        "non-changed": false,
                        "non-failed": false
                        },
                "revision-range": [ ]
                },
        "globalize": false,
        "print-details": false,
        "progress-level": 0
}
Options:
  -h [ --help ]              Prints help message
  -j [ --create-json-file ]  Creates a sample json file
  -l [ --list-algorithms ]   Lists the prioritization algorithms
```