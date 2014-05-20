Plugin base gen is a tool which creates the base files of a new plugin. The tool also changes and creates the required cmake files for compiling.

### Plugin naming recommendations
The name of the new plugin should follow the CamelCase naming convention.

Example plugin name: TestPerFile

```
usage: plugin-base-gen.ph [-h] [-n PLUGIN_NAME] [-t PLUGIN_TYPE] [-l]
                          [-d PLUGIN_DIRECTORY]

optional arguments:
  -h, --help            show this help message and exit
  -n PLUGIN_NAME, --plugin-name PLUGIN_NAME
                        The name of the new plugin.
  -t PLUGIN_TYPE, --plugin-type PLUGIN_TYPE
                        Type of the new plugin
  -l, --list-types      Lists type of the plugins
  -d PLUGIN_DIRECTORY, --plugin-directory PLUGIN_DIRECTORY
                        Path to plugin directory in project directory.
```