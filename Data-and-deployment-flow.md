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
