Welcome to the flink-realtime-streaming wiki!

## Roadmap

1. Basis ((i) and (ii) can independently implemented)
  1. Scheduler
    * Add an stop/(re)start functionality on task(paths*)
      * Analyse if this breaks distributions patterns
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