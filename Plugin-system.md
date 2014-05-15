Most of the algorithms are implemented by plugins. The plugins are loaded dynamically in the command line programs, so their functionality can be extended without modifying the main programs.

### Creating new plugin
You can create new plugin based on the interface class of the plugin types or you can use [[plugin-base-gen]] to generate the bases of the new plugin.

### Plugin types
 * changeset-reader
 * coverage-reader
 * fault-localization-technique
 * results-reader
 * test-suite-cluster
 * test-suite-metric
 * test-suite-prioritization
 * test-suite-reduction
