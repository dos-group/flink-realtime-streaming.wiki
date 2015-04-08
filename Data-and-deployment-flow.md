# Deployment/setup

# Nephele
JobManager
  1. StreamJobManagerPlugin
    - rewriteJobGraph -> create QosSetupManager with constraints
    - rewriteExecutionGraph -> register status/resource allocation listener @ QosSetupManager
  2. QosSetupManager, after all instances are allocated
    - compute qos graph + roles + distribute roles
TaskManager (Forwarder)
  3. StreamTaskManagerPlugin -> StreamJobEnvironment -> StreamTaskQosCoordinator -> register config listener
  4. deployRoles config from JM -> configCenter <- StreamTaskQosCoordinator -> install reporter
  5. QosReportForwarder receives first report -> announce reporter in report
TaskManager (QosManager)
  6. deploy roles -> build (shallow) qos graph in qos model (QosGroupVertex+Constraints)
  7. receive reporter announce -> add to qos graph (Vertices, Edged, Gates...)

# Data/statistics flow

## Nephele
TaskManager
  1. Reporter
    - EdgeLatencyReporter@InputGateReporterManager -> EdgeLatency
    - OutputChannelChannelStatisticsReporter@OutputGateReporterManager -> EdgeStatistics
    - AbstractVertexQosReporter -> VertexStatistics
  2. QosReportForwarderThread.addToNextReport(AbstractQosReportRecord) -> QosReport@AggregatedReport@QosReportForwarderThread
  3. QosManagerThread
    * QosModel.processQosReport
    * QosModel.findQosConstraintViolationsAndSummarize -> QosConstraintSummaries
    * OutputBufferLatencyManager.applyAndSendBufferAdjustments
  4. send via JobManager.processQosReport(QosConstraintSummaries)

JobManager
  5. StreamJobManagerPluging
  6. QosSetupManager.handleMessage
  7. ElasticTaskQosAutoScalingThread.enqueueMessage
