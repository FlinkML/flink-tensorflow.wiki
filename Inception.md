> [Wiki](Home) ▸ **Inception**

## Purpose

## Running
1. Download the inception5h model.
2. Launch the inception demo:
```
$ flink run -c org.apache.flink.contrib.tensorflow.examples.inception.Inception flink-tensorflow-examples/target/flink-tensorflow-examples_2.11-0.1-SNAPSHOT.jar <path-to-inception5h> <path-to-image-files>
```