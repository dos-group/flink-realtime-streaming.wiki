# Graph generation and converting process

## User side
1. StreamExecutionEnvironment: Collects flatMap etc in StreamGraph
2. env.execute calls StreamingJobGenerator: Converts StreamGraph into JobGraph

## JobManager
1. Adds JobGraph properties into ExecutionGraph