> [Wiki](Home) ▸ **Building**

## Build Example
A set of examples are provided as a ready-to-run JAR file.   To build:
```sh
$ mvn clean package
```

The build file is located at: `flink-tensorflow-examples/target/flink-tensorflow-examples_2.11-0.1-SNAPSHOT.jar`

### Run Tests
The project uses JUnit and the Maven Surefire plugin.  Be sure to add the
the native tensorflow library to the Java native library path.

To run the tests:
 
```sh
$ mvn surefire:test
```

