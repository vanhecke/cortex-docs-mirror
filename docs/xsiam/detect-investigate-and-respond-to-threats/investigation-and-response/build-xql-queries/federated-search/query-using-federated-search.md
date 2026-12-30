# Query using Federated Search

Path: Cortex XSIAM Documentation > Detect, Investigate, and respond to threats > Investigation and response > Build XQL queries > Federated Search > Query using Federated Search
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/detect-investigate-and-respond-to-threats/investigation-and-response/build-xql-queries/federated-search/query-using-federated-search
Products: cortex-xsiam
Summary: Query external data sources with Federated Search in Cortex XSIAM.
To query using Federated search, navigate to **Investigation & Response → Search → XQL Search** and run XQL queries against your external datasets.

You can build queries across external datasets and ingested datasets, giving you a powerful tool.

In its current version, Federated Search enables only ad-hoc queries via XQL Search. You can search, filter and use JOIN operations.

> **Note:** The following aren't available in Federated Search and remain exclusive to fully ingested data.
>
> **Note:** * Complex, cross-source analytical functions, for example correlations, widgets, dashboards, and APIs
> * `search`, `target` and `view` XQL stages

> **Note:** If there is a type mismatch between the schema and the data in the field, the query fails and Cortex XSIAM displays an error message. In this case, you must delete the external dataset, re-onboard it and make the required changes to the field type accordingly
