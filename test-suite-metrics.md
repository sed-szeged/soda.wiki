This application measures the given test suites with the specified options in a json config files.

```
USAGE:
        test-suite-metrics [-h|c|m|j]
        test-suite-metrics json file path
        test-suite-metrics directory which contains one or more json files

Options:
  -h [ --help ]                     Prints help message
  -j [ --create-json-file ]         Creates a sample json file
  -c [ --list-cluster-algorithms ]  Lists the cluster algorithms
  -m [ --list-metric-plugins ]      Lists the metric plugins

Json configuration file format:
{
    "coverage-data": "coverage file path",
    "results-data": "results file path",
    "revision": 1,
    "cluster-algorithm": "the name of the cluster algorithm to run before calculating the metrics",
    "metrics": [ "list of metrics to calculate" ],
    "globalize": true,
    "output-dir": "output directory"
}
```