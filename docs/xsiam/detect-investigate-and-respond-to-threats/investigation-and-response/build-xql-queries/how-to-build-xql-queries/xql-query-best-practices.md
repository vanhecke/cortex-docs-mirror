# XQL Query best practices

Path: Cortex XSIAM Documentation > Detect, Investigate, and respond to threats > Investigation and response > Build XQL queries > How to build XQL queries > XQL Query best practices
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/detect-investigate-and-respond-to-threats/investigation-and-response/build-xql-queries/how-to-build-xql-queries/xql-query-best-practices
Products: cortex-xsiam
Summary: Write effective and performant XQL queries in Cortex XSIAM.
Learn how to write Cortex Query Language (XQL) queries that return accurate results quickly and consume fewer compute units in Cortex XSIAM.

XQL queries run on a columnar, distributed query engine. A query's speed and cost depend mainly on how much data it reads, how much data moves between stages, how much computation each stage performs, and how much data it returns. Queries that do less work run faster, cost less, and are less likely to hit query limits or timeouts.

This guide describes how query performance works in Cortex XSIAM, and provides best practices, examples, and monitoring techniques that you can apply to investigation queries, widgets, correlation rules, BIOCs, scheduled queries, and XQL public API calls.


## Parts

- [Part 2](xql-query-best-practices--02-on-this-page.md)
- [Part 3](xql-query-best-practices--03-optimize-queries-for-widgets-and-dashboards.md)
