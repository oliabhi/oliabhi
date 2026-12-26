I'm Abhishek Oli. I run the lending data platform for a U.S. bank, as a lead data engineer at Incedo.

I'm also building two products. Both are in development and the repos are private for now.

**DagForge**: you describe a pipeline in YAML. It writes the Airflow DAG, makes up the test data, and runs the tests.

**DataSentinel**: when a table goes bad, it shows you everything downstream that is now wrong too.

The rest of my career is below. Read it from the bottom up, like any other Spark plan.

```text
>>> abhishek.explain("formatted")

== Physical Plan ==
Execute InsertIntoHiveTable (10)
+- AdaptiveSparkPlan (9)
   +- BatchEvalPython (8)
      +- HashAggregate (7)
         +- BroadcastHashJoin (6)
            :- Exchange (3)
            :  +- Project (2)
            :     +- Scan niet (1)
            +- BroadcastExchange (5)
               +- Scan cdac (4)


(10) Execute InsertIntoHiveTable
-- Incedo, 2024
-- Lead Data Engineer, team of 4+
Input: 2TB+ a day, 50+ datasets
Arguments: `lending`, overwrite=true
-- because reruns should be boring

(9) AdaptiveSparkPlan
Arguments: isFinalPlan=false

(8) BatchEvalPython
-- Blackbuck Insights, 2022
-- Senior Data Engineer
Input [2]: [geo, transactions]
Arguments: [ml_platform(), genai_apps()]

(7) HashAggregate
-- Vuclip / VIU, 2021
-- Associate Data Engineer
Input [1]: [clickstream]
Keys [1]: [day]
Functions [1]: [count(distinct user)]
-- also cut the BigQuery bill by 30%

(4) Scan cdac
-- C-DAC ACTS, 2021
Output [1]: [pg_diploma_big_data]

(3) Exchange
-- Wipro for ICICI Bank, 2019
-- Finacle workflows, 14+ geographies
Arguments: hashpartitioning(geo, 14)

(2) Project
-- WebBee Global, 2019
-- first job, REST APIs
Output [2]: [shopify, bigcommerce]

(1) Scan niet
-- NIET, 2019
Output [1]: [btech_computer_science]
```

[oliabhi.github.io](https://oliabhi.github.io/) / [LinkedIn](https://linkedin.com/in/oliabhi) / [oliabhi2016@gmail.com](mailto:oliabhi2016@gmail.com)
