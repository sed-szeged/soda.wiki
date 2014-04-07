This command line program can read and save data from the binary formats in a human readable format.
```
Allowed options:
  -h [ --help ]                     Produce this help message.
  -S [ --selection-data ]           Connect the loaded coverage, results and changeset informations.
  -c [ --load-coverage ] arg        The coverage binary to work with.
  --dump-coverage-data arg          Save the content of binary matrix,
  --dump-coverage-testcases arg     Save the test cases stored in the coverage matrix.
  --dump-coverage-code-elements arg Save the code elements stored in the coverage matrix.
  -r [ --load-results ] arg         The results binary to work with.
  --dump-results-testcases arg      Save the test cases stored in the results binary.
  --dump-results-revisions arg      Save the revisions stored in the results binary.
  --dump-results-execution arg      Save the execution information stored in the results binary.
  --dump-results-passfail arg       Save the pass fail information stored in the results binary.
  -x [ --load-changes ] arg         The changeset binary to work with.
  --dump-changes-code-elements arg  Save the changed code elements stored in the changeset binary.
  -w [ --with-names ]               Save the coverage data and results data with names instead of ids.
  -q [ --quiet ]                    Silent mode
```