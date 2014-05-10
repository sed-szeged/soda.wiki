This tool can create SoDA coverage, results and changeset matrices from raw data sources. RawDataReader converts the given data with the selected reader plugin to SoDA [[binary formats]].

```
Allowed options:
  -h [ --help ]                   produce help message
  -t [ --type ] arg               type of reading. Could be: coverage, results,
                                  changeset
  -m [ --mode ] arg               the reading mode
  -l [ --list ]                   list the available reading modes
  -o [ --output ] arg             output file
  -p [ --path ] arg               path to input directory
  -c [ --cut-source-path ] arg    removes the matched part from the code 
                                  element names used by gcov reader plugin
  -f [ --filter-input-files ] arg regex, skips the matched input files. 
                                  Multiple expressions are separated with 
                                  commas. Used by gcov reader plugin
```