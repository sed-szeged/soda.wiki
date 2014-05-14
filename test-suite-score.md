This application calculates the score of given test suites in terms fault localization and detection with the specified options in a json config files.

```
USAGE:
        test-suite-score [-h|c|f|j]
        test-suite-score json file path
        test-suite-score directory which contains one or more json files

Options:
  -h [ --help ]                         Prints help message
  -j [ --create-json-file ]             Creates a sample json file
  -c [ --list-cluster-algorithms ]      Lists the cluster algorithms
  -f [ --list-fault-localization-techniques ] 
                                        Lists the fault localization technique 
                                        plugins

Json configuration file format:
{
        "coverage-data": "coverage file path",
        "results-data": "results file path",
        "cluster-algorithm": "the name of the cluster algorithm to run before calculating the scores",
        "fault-localization-techniques": [ "list of fault localization techniques to use" ],
        "globalize": true,
        "output-dir": "output directory",
        "selected-revisions":
        [ // multiple revisions with the required parameters
                {
                        "revision": 1,
                        "failed-code-elements": [ "list of code elements that casue the failure of the test cases (by their string representation)" ],
                        "total-failed-testcases": 125 //The total number of failing testcases in the whole test suite (without any reduction or selection and clusterization).
                }
        ]
}
```