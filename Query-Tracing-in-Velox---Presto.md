# Query Tracing in Velox / Presto

This document provides a step-by-step demonstration of how to enable and use query tracing in Presto with Velox. Tracing is a powerful debugging tool that helps you capture and analyze execution details for specific fragments and plan nodes within a query.

### References
* [Tracing - velox documentation](https://facebookincubator.github.io/velox/develop/debugging/tracing.html)
* [Tracing - config properties](https://facebookincubator.github.io/velox/configs.html#tracing)
* [Tracing - blog post](https://velox-lib.io/blog/velox-query-tracing/)


# Example Query

Suppose we want to trace the following aggregation query:
```sql
SELECT DATE(orderdate) AS orderday,
       COUNT(*) AS total_orders,
       SUM(totalprice) AS total_revenue
FROM orders
GROUP BY DATE(orderdate);
```

## Step 1: Obtain Fragment and Plan Node IDs
Run the query with EXPLAIN (TYPE DISTRIBUTED) to generate the detailed query plan. This plan provides the fragment IDs and plan node IDs that we need for tracing.

```sql
EXPLAIN (Type Distributed) 
SELECT
DATE(orderdate) AS orderday,
COUNT(*) AS total_orders,
SUM(totalprice) AS total_revenue
FROM orders
GROUP BY DATE(orderdate);
```

Sample Output
```
                                                                                                                                                 Query Plan
------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
 Fragment 0 [SINGLE]
     Output layout: [date, count, sum]
     Output partitioning: SINGLE []
     Output encoding: COLUMNAR
     Stage Execution Strategy: UNGROUPED_EXECUTION
     - Output[PlanNodeId 8][orderday, total_orders, total_revenue] => [date:date, count:bigint, sum:double]
             orderday := date (3:1)
             total_orders := count (4:1)
             total_revenue := sum (5:1)
         - RemoteSource[1] => [date:date, count:bigint, sum:double]

 Fragment 1 [HASH]
     Output layout: [date, count, sum]
     Output partitioning: SINGLE []
     Output encoding: COLUMNAR
     Stage Execution Strategy: UNGROUPED_EXECUTION
     - Aggregate(FINAL)[date][PlanNodeId 3] => [date:date, count:bigint, sum:double]
             count := "presto.default.count"((count_12)) (4:1)
             sum := "presto.default.sum"((sum_13)) (5:1)
         - LocalExchange[PlanNodeId 294][HASH] (date) => [date:date, count_12:bigint, sum_13:double]
             - RemoteSource[2] => [date:date, count_12:bigint, sum_13:double]

 Fragment 2 [SOURCE]
     Output layout: [date, count_12, sum_13]
     Output partitioning: HASH [date]
     Output encoding: COLUMNAR
     Stage Execution Strategy: UNGROUPED_EXECUTION
     - Aggregate(PARTIAL)[date][PlanNodeId 298] => [date:date, count_12:bigint, sum_13:double]
             count_12 := "presto.default.count"(*) (4:1)
             sum_13 := "presto.default.sum"((totalprice)) (5:1)
         - ScanProject[PlanNodeId 0,1][table = TableHandle {connectorId='hive', connectorHandle='HiveTableHandle{schemaName=tpch, tableName=orders, analyzePartitionValues=Optional.empty}', layout='Optional[tpch.orders{}]'}, grouped = false, projectLocality = LOCAL] => [date:date, totalprice:double]
                 Estimates: {source: CostBasedSourceInfo, rows: 15,000 (336.91kB), cpu: 360,000.00, memory: 0.00, network: 0.00}/{source: CostBasedSourceInfo, rows: 15,000 (336.91kB), cpu: 570,000.00, memory: 0.00, network: 0.00}
                 date := date(orderdate) (6:7)
                 LAYOUT: tpch.orders{}
                 orderdate := orderdate:string:4:REGULAR (6:6)
                 totalprice := totalprice:double:3:REGULAR (6:6)


(1 row)
```
From this plan, we identify:
* Fragment ID: 2
* Plan Node ID: 298

##  Step 2: Enable Query Tracing
To trace execution at the chosen plan node, configure the following session properties in presto-cli:
```sql
set session native_query_trace_enabled=true;
set session native_query_trace_node_id='298';
set session native_query_trace_fragment_id='2';
set session native_query_trace_dir='/Users/joe/Developer/queryTrace';
set session native_query_trace_max_bytes=1000000;
```
For detailed explanations of these properties, see [Config properties](https://facebookincubator.github.io/velox/configs.html#tracing)

## Step 3 : Generate and Review a Trace Summary

Once the query trace is collected, copy the traced folder (from cloud or cluster storage) to your local machine or any environment where you want to analyze the query.

Use the velox_query_replayer tool (built under <velox_repo>/cmake-build-debug/velox/tool/trace) to generate a summary of the captured trace:

```
GLOG_logtostderr=1 GLOG_v=1 ./velox_query_replayer \
  --root_dir /Users/joe/Developer/queryTrace \
  --function_prefix presto.default. \
  --summary=true \
  --query_id 20250819_083831_00024_7tru8 \
  --task_id 20250819_083831_00024_7tru8.2.0.0.0 \
  --node_id 298
```

The program arguments should match the traced query’s metadata (query ID, task ID, node ID, etc.) as described in the [storage location documentation](https://facebookincubator.github.io/velox/develop/debugging/tracing.html#storage-location).

Sample summary
```
I20250819 14:54:48.833676 825493 SharedArbitrator.cpp:300] [MEM] Start memory reclaim executor with 5 threads
I20250819 14:54:48.834131 825493 SharedArbitrator.cpp:382] [MEM] Global arbitration abort capacity limits: 1073741824,536870912,268435456,134217728,67108864,33554432,0
I20250819 14:54:48.834154 825493 SharedArbitrator.cpp:398] [MEM] Global arbitration spill capacity limits: 4294967296,2147483648,1073741824,536870912,268435456,134217728
I20250819 14:54:48.834190 825493 SharedArbitrator.cpp:307] [MEM] Shared arbitrator created with 8388608.00TB capacity, 0B reserved capacity
I20250819 14:54:48.834204 825493 SharedArbitrator.cpp:312] [MEM] Arbitration config: max arbitration time 5m 0s, global memory reclaim percentage 10, global arbitration abort time ratio 0.5, global arbitration skip spill 0
I20250819 14:54:48.834211 825493 SharedArbitrator.cpp:321] [MEM] Memory pool participant config: initCapacity 256.00MB, minCapacity 0B, fastExponentialGrowthCapacityLimit 512.00MB, slowCapacityGrowRatio 0.25, minFreeCapacity 128.00MB, minFreeCapacityRatio 0.25, minReclaimBytes 128.00MB, minReclaimPct 0.25
I20250819 14:54:48.834235 825514 SharedArbitrator.cpp:1039] [MEM] Global arbitration controller started
I20250819 14:54:48.942549 825493 TraceReplayRunner.cpp:231]
++++++Query trace summary++++++
Number of tasks: 1

++++++Query configs++++++
	presto.array_agg.ignore_nulls: false
	session_timezone: Asia/Kolkata
	driver_cpu_time_slice_limit_ms: 1000
	max_partial_aggregation_memory: 16777216
	join_spill_enabled: true
	query_trace_dir: /Users/joe/Developer/queryTrace
	request_data_sizes_max_wait_sec: 10
	mutable-config: true
	query_max_memory_per_node: 4GB
	query_trace_task_reg_exp: .*\.2\..*\..*\..*
	max_page_partitioning_buffer_size: 33554432
	spill_file_create_config:
	order_by_spill_enabled: true
	max_local_exchange_partition_buffer_size: 65536
	query_trace_enabled: true
	adjust_timestamp_to_session_timezone: true
	spill_enabled: false
	query_trace_node_id: 298
	query_trace_max_bytes: 1000000
	aggregation_spill_enabled: true
	max_output_buffer_size: 33554432
	max_split_preload_per_driver: 2

++++++Connector configs++++++

++++++Task query plan++++++
-- Aggregation[298][PARTIAL [date] count_12 := presto.default.count(), sum_13 := presto.default.sum("totalprice")] -> date:DATE, count_12:BIGINT, sum_13:DOUBLE
  -- DummySource[][] -> date:DATE, totalprice:DOUBLE

++++++Task Summaries++++++

++++++Task 20250819_083831_00024_7tru8.2.0.0.0++++++

++++++Pipeline 0++++++
driver 0: opType PartialAggregation, inputRows 0,  inputBytes 0B, rawInputRows 0, rawInputBytes 0B, peakMemory 30.00KB
driver 1: opType PartialAggregation, inputRows 0,  inputBytes 0B, rawInputRows 0, rawInputBytes 0B, peakMemory 30.00KB
driver 2: opType PartialAggregation, inputRows 7500,  inputBytes 38.89KB, rawInputRows 0, rawInputBytes 0B, peakMemory 568.00KB
driver 3: opType PartialAggregation, inputRows 0,  inputBytes 0B, rawInputRows 0, rawInputBytes 0B, peakMemory 30.00KB
driver 4: opType PartialAggregation, inputRows 0,  inputBytes 0B, rawInputRows 0, rawInputBytes 0B, peakMemory 30.00KB
driver 5: opType PartialAggregation, inputRows 0,  inputBytes 0B, rawInputRows 0, rawInputBytes 0B, peakMemory 30.00KB
driver 6: opType PartialAggregation, inputRows 0,  inputBytes 0B, rawInputRows 0, rawInputBytes 0B, peakMemory 30.00KB
driver 7: opType PartialAggregation, inputRows 0,  inputBytes 0B, rawInputRows 0, rawInputBytes 0B, peakMemory 30.00KB
driver 8: opType PartialAggregation, inputRows 0,  inputBytes 0B, rawInputRows 0, rawInputBytes 0B, peakMemory 30.00KB
driver 9: opType PartialAggregation, inputRows 7500,  inputBytes 38.88KB, rawInputRows 0, rawInputBytes 0B, peakMemory 568.00KB
I20250819 14:54:48.946882 825493 SharedArbitrator.cpp:418] [MEM] Stopping global arbitration controller
I20250819 14:54:48.946919 825514 SharedArbitrator.cpp:1054] [MEM] Global arbitration controller stopped
I20250819 14:54:48.946954 825493 SharedArbitrator.cpp:422] [MEM] Global arbitration controller stopped
I20250819 14:54:48.946964 825493 SharedArbitrator.cpp:337] [MEM] Stopping memory reclaim executor 'MemoryReclaim': threads: 0/5, task queue: 0
I20250819 14:54:48.946993 825493 SharedArbitrator.cpp:344] [MEM] Memory reclaim executor stopped
```

## Step 4 : Replay the Traced Query

To further debug or reproduce issues, you can replay the captured query with the same tool. Since the actual input data and operator state are stored in the trace, replay runs the query deterministically, enabling deep debugging (e.g., in CLion).

Run velox_query_replayer with the following arguments:
```
--root_dir /Users/<User>/Developer/tracedQuery
--function_prefix presto.default.
--query_id 20250819_054637_00023_7tru8
--task_id 20250819_054637_00023_7tru8.2.0.0.0
--node_id 298
```
You can attach a debugger (e.g., CLion) to step through the query execution, inspect operator internals, or reproduce failures.
