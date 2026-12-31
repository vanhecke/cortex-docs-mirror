# Query using Federated Search
> Query external data sources with Federated Search in Cortex XSIAM.
Applies to: XSIAM
Other versions: XSIAM `../../../../detect-investigate-and-respond-to-threats/investigation-and-response/build-xql-queries/federated-search/query-using-federated-search.md`
src: cortex-xsiam/reference-and-developer-docs/cortex-agentix-xql/build-xql-queries/federated-search/query-using-federated-search

**Note:**
Federated Search is not enabled by default. To enable it in your tenant, contact your Customer Support Team.

To query using Federated search, navigate to **Investigation & Response → Search → XQL Search** and run XQL queries against your external datasets.

You can build queries across external datasets and ingested datasets, giving you a powerful tool.

In its current version, Federated Search enables only ad-hoc queries via XQL Search. You can search, filter and use JOIN operations.

**Note:**
The following aren't available in Federated Search and remain exclusive to fully ingested data.

* Complex, cross-source analytical functions, for example correlations, widgets, dashboards, and APIs
* `search`, `target` and `view` XQL stages

**Note:**
If there is a type mismatch between the schema and the data in the field, the query fails and Cortex XSIAM displays an error message. In this case, you must delete the external dataset, re-onboard it and make the required changes to the field type accordingly
