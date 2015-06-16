# Compile
```mvn package -DskipTests```

Distribution is in _flink-dist/target/flink-0.9-SNAPSHOT-bin/flink-0.9-SNAPSHOT_

# Config
Change at least the following config settings in _conf/flink-conf.yaml_:
  * jobmanager.rpc.address: wally-master.cit.tu-berlin.de
  * jobmanager.rpc.port: 6123
  * jobmanager.web.port: 8081 
  * webclient.port: 8080
  * taskmanager.heap.mb: 512
  * taskmanager.numberOfTaskSlots: 7  (or 8?)

# Single jar files (instead of one fat-jar distribution file)
Use https://github.com/citlab/flink-realtime-streaming/commit/14675fadf5697b116beb471823c5106d558c5667

(R)Sync files from ```flink-dist/target/flink-0.9-SNAPSHOT-lib/flink-0.9-SNAPSHOT/lib/```.