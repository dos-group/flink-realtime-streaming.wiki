This pages describes heavy changes while porting nephele-streaming into flink.

### Distributed QosManager/Forwarder
Dropped in Flink version. Every TaskManager has one QosForwarder per Job. One central QosManager is located on JobManager.

### QosReporterConfig/IDs
QosReporterConfigs are now the job graph part and generated in stream -> job graph conversation. QosReporterIDs are the execution graph part and generated at runtime / task deployment.

### QosGraph/GraphFactory/Model and reporter announcements
Since we have no distributed QosManagers, everything is now handled at job manager side. The QosGraph is  generated with QosJobVertices/Edges at job deployment and filled with QosVertices at task deployment. Due to the fact that job managers can listen on task deployment events, no announcements are required/send anymore.