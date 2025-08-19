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
set session native_query_trace_dir='<root directory to store the tracing data>';
set session native_query_trace_max_bytes=1000000;
```
For detailed explanations of these properties, see [Config properties](https://facebookincubator.github.io/velox/configs.html#tracing)

## Step 3 : Replay the traced query

Copy the traced folder from the cloud to local or where you wnat to rerun the query. Refer [trace tool usage ](https://facebookincubator.github.io/velox/develop/debugging/tracing.html#query-trace-tool-usage)

Open Clion - Modify `velox_query_replayer` and add program arguments, the folder should follow the [storage location](https://facebookincubator.github.io/velox/develop/debugging/tracing.html#storage-location)
```
--root_dir
/Users/<User>/Developer/tracedQuery
--function_prefix
presto.default.
--query_id
20250819_054637_00023_7tru8
--task_id
20250819_054637_00023_7tru8.2.0.0.0
--node_id
298
```