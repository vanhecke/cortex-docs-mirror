# Manage compute units
> Manage Cortex XSIAM compute units for API, Apps, and Cold Storage XQL queries.
Applies to: XSIAM
Topics: admin, data-retention
Other versions: AGENTIX `../../configure-cortex-agentix/data-management/manage-compute-units.md`; CLOUD-PM CLOUD-RT DSPM `../../data-management/manage-compute-units.md`; XDR `../../configure-cortex-xdr/data-management/manage-compute-units.md`
src: cortex-xsiam/configure-cortex-xsiam/data-management/manage-compute-units

Cortex XSIAM uses compute units (CU) for these types of queries:

* **API Queries:** When you run Cortex Query Language (XQL) queries on your data sources via APIs, each XQL query API consumes CU based on the timeframe, complexity, and number of API response results.
* **Apps**: The Notebooks instance consumes 1000 CU each day, and BigQuery queries consume CU based on the timeframe, complexity, and number of results. Apps are charged daily at 00:00 UTC.
*   **Cold Storage Queries**: Cold Storage is a data retention offering for cheaper storage, usually for long-term compliance needs, with limited search options. You can perform queries on Cold Storage data using the following dataset formats:

    * For typical cold storage queries: `cold_dataset = <dataset name>`
    * For historical data imported into cold storage queries: `cold_dataset = archive_<dataset name>`.

    For more information, see [Import historical data into cold storage](archived-data/import-historical-data-into-cold-storage.md).

    These cold storage queries consume CU according to the following calculations:

    * Amount of data queried. 1CU for querying 35GB of data.
    * Timeframe, complexity, and the number of Cold Storage response results of each XQL Cold Storage query.

    When you query Cold Storage data, the rewarmed data is saved in a temporary hot storage cache available for subsequent queries on the same time range at no additional cost. The rewarmed data is available in the cache for 24 hours, and on each re-query, the cached data is extended for 24 hours, for up to 7 days.

    The CU consumption of cold storage queries is based on the number of days in the query time frame. For example, when querying 1 hour of a specific day, the CU of querying this entire day is consumed. When querying 1 hour that extends past 2 days, such as from 23:50 to 00:50 of the following day, the CU of querying these two days is consumed.

**Warning:**
Agentic and LLM information is shown only for informational purposes and does not currently consume compute units.
