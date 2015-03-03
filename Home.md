Welcome to the flink-realtime-streaming wiki!

## Roadmap

1. Latency Constraints for Flink's Streaming API
 * **Goal**: Allow users to specify latency constraints for jobs using the regular Streaming API (not JobGraph)
  * **Steps**:
    * Define syntax: How to specify constraints in Streaming API?
      * [[Constraint API v1]]
    * Define Semantics. What do the constraints mean for data processing via the Streaming API?
  * **Risks**:
    * Streaming API semantics will likely break with autoscaling.  Everything that is not map() or flatMap() will break, particularly grouped Streams and windowed Streams
  * **Hints**:
    * It might be useful to look at [Storm's Trident API](https://storm.apache.org/documentation/Trident-tutorial.html). It has somewhat similar semantics 

2. Qos Statistics Infrastructure
  * **Goal**:

  * **Steps**:

  * **Risks**:

  * **Hints**:

3. Qos Web Interface
  * **Goal**:

  * **Steps**:

  * **Risks**:

  * **Hints**:

4. Adaptive Output Batching
  * **Goal**:

  * **Steps**:

  * **Risks**:

  * **Hints**:


5. Elastic Scaling
  * **Goal**:

  * **Steps**:

  * **Risks**:

  * **Hints**:

## Roadmap sketch
1. Basis ((i) and (ii) can independently implemented)
  1. Scheduler and ExecutionGraph
    * Add suspend/resume functionality for task(paths*)
      * Prerequisite: What does this break?
      * Implement this.
    * Add some hooks, that we can extend / add custome schedulers
  2. Statistics (QoS-Forwarder/Manager in nephele)
    * Identify all interesting points where we need statistics (Gates/Channels...)
      * Do we need to modify the core or only the streaming project?
      * Implement statistics collector and/or develop hooks
      * Write some documentation this time (what gets where collected)
    * Use single receiver/manager at job manager (instead of distributed managers)
    * Merge with Flink statistics as soon as possible
2. Bring it together
  * Add constraint configs to task configs
  * Add BufferManager
  * Add advanced scheduler
3. Extend web interface
  * Statistics plots
  * Manual scale up/down button and APIs

*) Scaling affects direct/point-wise connected tasks, aka a path/line of tasks

## Nephele vs. Flink equivalents (aka renamed parts)

### Job construction
Parallelism:
  * Nephele: ```setNumberOfSubtasks(...)```
  * Flink ENV default: ``setDegreeOfParallelism(...)```
  * Flink after Operator: ```setParallelism(...)```

Task configuration:
  * Nephele via configurations: ```...task.getConfiguration()...```
  * Flink via configurations (not supported in streaming): ```...withParams(...)```
  * Flink via serialization: ```flatMap( new SuperMapper(....) )```



## Important Links/Parts/Issues/Changes

Statistics:
  * https://issues.apache.org/jira/browse/FLINK-1297
  * https://github.com/stratosphere/flink/tree/FLINK-1297

Akka:
  * Initial commit: https://github.com/apache/flink/pull/149

Scheduling:
  * Disable lazy scheduling:
     [here](github.com/apache/flink/commit/ad31f611150b4b95147dca26932b7ad11bb4b920)
     [here](github.com/apache/flink/commit/3896831253100b1fa5935fc5bab4b7222aeabedf)

Flink Roadmap(s):
  * https://docs.google.com/document/d/1QZ0NJC03pOBqE6vbK1Ot4bXwoBcszIqzbZ8a6B5vSEo/edit?usp=sharing
  * https://cwiki.apache.org/confluence/display/FLINK/Flink+Roadmap
  * https://cwiki.apache.org/confluence/display/FLINK/Project+Ideas