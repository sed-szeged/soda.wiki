The SoDA library has a plugin that can create a SoDA coverage matrix from gcov result files. The name of this plugin is gcov coverage reader plugin.

Here you can find some steps about creating SoDA coverage matrix from gcov files.

1. You have to create gcov files from your source code. You can find more information about gcov [here](http://gcc.gnu.org/onlinedocs/gcc/Gcov.html).
2. You have to organise your gcov files from multiple test cases into a specified directory hierarchy in order to create a correct coverage matrix with rawDataReader.
3. You have to run rawDataReader with the approptiate parameters.

## Notes about gcov coverage reader plugin

### Required directory structure:

```
    |-srcDir <- main directory which path you have to pass as a parameter to rawDataReader
    |---testcase1 <- first subdirectory names are taken as test case name in the coverage matrix
    |-----Source.cpp.gcov <- reads coverage data from gcov files
    |-----directory <- the plugin reads recursively all subdirectories in test case directories
    |---testcase2
    |-----Source.cpp.gcov
    |-----directory
```

### Gcov file processing

The plugin reads files with gcov extension line by line and stores the not filtered lines as code elements in the coverage matrix.

If you have gcov files which you would like to filter from your coverage matrix than set `--filter-input-files` parameter in rawDatareader.

The given regular expressions will be matched with the first line of the gcov file which contains a file path.

### Code element names
Code element names are combined from the file path and the line number.

Example code element name: `/opt/project/src/sample.cpp:28`

If you set the `--cut-source-path` parameter in rawDataReader than you can remove the not needed parts from the code element name.

Example  with `--cut-source-path /opt/project/` parameter: `src/sample.cpp:28`

Lines which begins with `{, }, //, #` and lines between `/*` and `*/` characters will be skipped.