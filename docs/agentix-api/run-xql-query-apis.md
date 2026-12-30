# Run XQL query APIs

Path: Cortex AgentiX APIs > Run XQL query APIs
Source: https://cortex-docs.paloaltonetworks.com/agentix-api/run-xql-query-apis
Products: cortex-agentix
Cortex AgentiX enables you to run XQL queries on your data sources using a series of APIs. To execute XQL APIs you must have:

* A valid API key and API key ID. API keys with any role can run XQL queries.
* Available query quota.

Query quota is made up of query units that enable you to run XQL APIs. Each XQL API query entails a cost of query units calculated according to the complexity and number of search results. The query cost for each API query is displayed in the [Get Query Results](cortex-agentix/xql-query.md) API. You can also track the query cost per XQL API search, overall usage, and remaining quota in Cortex AgentiX or by running a [Get XQL Query Quota](cortex-agentix/xql-query.md) API. Cortex AgentiX provides a free daily quota relative to your license size for you to run XQL API queries.

> **Note**: You will be able to purchase additional query units in future Cortex AgentiX versions.

To execute a XQL API, you need to run a series of APIs. Each API requires a response value from the previous API to continue. This allows you to track the number of XQL queries you want to run, which in turn helps you manage your daily quota. Queries called without enough quota will fail. To ensure you don't surpass your quota, Cortex AgentiX allows you to run up to four API queries in parallel.

Run the following APIs to call an XQL query:

1. [**Start an XQL Query**](cortex-agentix/xql-query.md)—Run an XQL query. Response returns a unique execution ID used to retrieve the results by the [Get XQL Query Results](cortex-agentix/xql-query.md) API.
2. [**Get XQL Query Results**](cortex-agentix/xql-query.md)—Retrieve XQL query results. API displays up to 1,000 results. If query generated more than 1,000 results, the response returns a unique stream ID used to retrieve additional results by the [Get XQL Query Results Stream](cortex-agentix/xql-query.md) API.
3. [**Get XQL Query Results Stream**](cortex-agentix/xql-query.md)—Retrieve XQL query with more than 1,000 results.
