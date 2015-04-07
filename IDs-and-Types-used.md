# Nephele

ExecutionGroupVertex (JobVertexID)
  * (n = parallelism) ExecutionVertex (ExecutionVertexID)
    * ExecutionGate (GateID)
      * ExecutionEdge (belongs to ExecutionGroupEdge)
        * input/output channel (ChannelID)
        * input/output Gates (GateID)

# Flink
 * ExecutionJobVertex
 * ExecutionVertex
   * jobVertex (ExecutionJobVertex)
   * subTaskIndex (int)
   * currentExecution (Execution)
   * resultPartitions (IntermediateResultPartition)
 * Execution
   * vertex (ExecutionVertex)
   * attemptID (ExecutionAttemptID)
   * state, task manager connection, simple slot...
 * ExecutionEdge
   * inputNum (int)
   * source (IntermediateResultPartition)
   * target (ExecutionVertex)

See SingleInputGate:
 * IntermediateResult (IntermediateDataSetID)
   * producer (ExecutionJobVertex)
   * n partitions (IntermediateResultPartition), n = num parallel producer
 * ResultPartitionID (Runtime IntermediateResultPartition identifier)
   * partition (IntermediateResultPartitionID)
   * producer (ExecutionAttemptID)
 * InputChannel
   * channelIndex (int)
   * partition (ResultPartitionID)
   * inputGate (SingleInputGate)