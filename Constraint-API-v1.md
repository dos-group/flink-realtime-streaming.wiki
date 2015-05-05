### Fluent API:
One basic 30ms constraint (no overlapping) can be named or not:
```
...beginLatencyConstraint(30) // auto generated name
...flatMap...
...finishLatencyConstraint()
```

Two (overlapping) linear constraints need unique names:
```
...beginLatencyConstraint("constraint one", 30)
...
...beginLatencyConstraint("constraint two", 20)
...
...finishLatencyConstraint("constraint one")
...
...finishLatencyConstraint("constraint two")
```

The fluent API methods map to "non-fluent" methods:
```
stream2 = stream1.beginLatencyConstraint(30)
 .flatMap...
 .finishLatencyConstraint()
```

maps to:

```
stream1.constrainLatencyBetween(stream2, 20)
```

### What to include?
1. Include Edge + Task
2. If pre/successor is source or sink task: include only edge