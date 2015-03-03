One basic 30ms constraint (no overlapping) can be named or not:
```
...openQosConstraint(30) // auto generated name
...flatMap...
...finishQosConstraint()
```

Two (overlapping) linear constraints need unique names:
```
...openQosConstraint("constraint one", 30)
...
...openQosConstraint("constraint two", 20)
...
...closeQosConstraint("constraint one")
...
...closeQosConstraint("constraint two")
```