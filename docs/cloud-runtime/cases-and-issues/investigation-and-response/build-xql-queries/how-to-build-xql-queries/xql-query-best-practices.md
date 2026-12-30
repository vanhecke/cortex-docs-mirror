# XQL Query best practices

Path: Cortex Cloud Runtime Security > Cases and issues > Investigation and response > Build XQL queries > How to build XQL queries > XQL Query best practices
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/cases-and-issues/investigation-and-response/build-xql-queries/how-to-build-xql-queries/xql-query-best-practices
Products: cortex-cloud, cortex-cloud-runtime
Summary: Write effective and performant XQL queries in Cortex Cloud Runtime Security
Learn how to write Cortex Query Language (XQL) queries that return accurate results quickly and consume fewer compute units in Cortex Cloud Runtime.

XQL queries run on a columnar, distributed query engine. A query's speed and cost depend mainly on how much data it reads, how much data moves between stages, how much computation each stage performs, and how much data it returns. Queries that do less work run faster, cost less, and are less likely to hit query limits or timeouts.

This guide describes how query performance works in Cortex Cloud Runtime, and provides best practices, examples, and monitoring techniques that you can apply to investigation queries, widgets, correlation rules, BIOCs, scheduled queries, and XQL public API calls.

* [Why query performance matters](#why-query-performance-matters)
* [What affects query performance](#what-affects-query-performance)
* [Use the recommended stage order](#use-the-recommended-stage-order)
* [Reduce the data that a query reads](#reduce-the-data-that-a-query-reads)
* [Choose the right data source](#choose-the-right-data-source)
* [Optimize filters](#optimize-filters)
* [Optimize aggregations, joins, and deduplication](#optimize-aggregations-joins-and-deduplication)
* [Use functions efficiently](#use-functions-efficiently)
* [Manage result size and query complexity](#manage-result-size-and-query-complexity)
* [Optimize queries for widgets and dashboards](#optimize-queries-for-widgets-and-dashboards)
* [Write readable, maintainable queries](#write-readable-maintainable-queries)
* [Monitor query performance and cost](#monitor-query-performance-and-cost)
* [Query limits, timeouts, and compute units](#query-limits-timeouts-and-compute-units)
* [Example: Optimize a query step by step](#example-optimize-a-query-step-by-step)
* [Common XQL syntax considerations](#common-xql-syntax-considerations)
* [Optimization checklist](#optimization-checklist)

***


## Parts

- [Part 2](xql-query-best-practices--02-why-query-performance-matters.md)
- [Part 3](xql-query-best-practices--03-write-readable-maintainable-queries.md)
