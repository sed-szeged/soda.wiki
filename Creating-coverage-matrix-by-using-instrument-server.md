The SoDA library has a command line tool that can create a SoDA coverage matrix when you executing your instrumented code. The name of the tool is _instrumentServer_.

Here you can find the steps to instrument your code using the GCC compiler and the instrumentation code provided by the library.

1. You have to compile the SoDA/cl/instrumentServer/instrument.c into your project.
2. Start the instrumentServer command line tool:

```
./instrumentServer -c path/to/output -d path/to/the/binaries/root
```
3. Set the INSTRUMENT environmental variable:

```
export INSTRUMENT=1
```
4. Set the TEST_NAME environmental variable to the actual test:

```
export TEST_NAME="sample-test"
```
5. Execute your application.
6. Hit Ctrl+C to stop the instrument server and save the output.


##### Sample application:

There is a sample application in the SoDA/cl/SodaTools/instrumentServer/sample directory. Execute test-sample.sh after you have started the instrument server.