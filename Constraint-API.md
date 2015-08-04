# Getting Started

Defining a constraint using the streaming fluent API is as easy as:
```
source.beginLatencyConstraint(30)
    .map(...).finishLatencyConstraint()
    .addSink(...);
```
This will define a 30 ms constraint starting with the `source->map` and ending with the `map->sink` edge. Thus, the constraint will include the following sequence:
```
(source)->map->(sink)
```
where the parentheses mean that the task itself is not included in the constraint. This is true for source and sink tasks. In case of non-source or non-sink tasks the vertex will be included in the constraint as well.

For example the following constraint definition:
```
source
    .flatMap(...).beginLatencyConstraint(30)
    .map(...).finishLatencyConstraint()
    .flatMap(...)
    .addSink(...);
```
will result in this constraint sequence:
```
flatMap->map->flatMap
```
Note that in this case the starting and ending vertices are included.

# Setting Sampling Strategy

Setting the sampling strategy can be achieved using the a setter on a Data Stream

```
source
    .flatMap(...).setSamplingStrategy(SamplingStrategy.READ_WRITE).beginLatencyConstraint(30)
    .map(...).finishLatencyConstraint()
    .flatMap(...)
    .addSink(...);
```
This will set the sampling strategy to READ_WRITE.