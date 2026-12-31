# Manage compute units
> Learn more about managing and tracking your compute units usage for API and Cold Storage XQL queries.
Applies to: CLOUD-PM CLOUD-RT DSPM
Other versions: AGENTIX `../configure-cortex-agentix/data-management/manage-compute-units.md`; XDR `../configure-cortex-xdr/data-management/manage-compute-units.md`; XSIAM `../configure-cortex-xsiam/data-management/manage-compute-units.md`
src: cortex-cloud-posture-management/data-management/manage-compute-units, cortex-cloud-runtime-security/data-management/manage-compute-units, data-security-documentation/data-management/manage-compute-units

Cortex uses compute units (CU) for these types of queries:

* API Queries: When running Cortex Query Language (XQL) queries on your data sources using APIs, each XQL query API consumes CU based on the timeframe, complexity, and number of API response results.
*   Cold Storage Queries: Cold Storage is a data retention offering for cheaper storage, usually for long-term compliance needs, with limited search options. You can perform queries on Cold Storage data using the following dataset formats:

    * For typical cold storage queries: `cold_dataset = <dataset name>`
    *   For historical data imported into cold storage queries: `cold_dataset = archive_<dataset name>`.

[only CLOUD-PM CLOUD-RT]

### Note
For more information, see [Import historical data into cold storage](https://github.com/iKettles/palo-alto-networks-gitbook/tree/iain/import/document/preview/1252335/README.md#UUID-c28eadd2-0e34-224f-891b-23dfe998b208).

[/only]

[only DSPM]

### Note
For more information, see Import historical data into cold storage.

[/only]

    These cold storage queries consume CU according to the following calculations:

    * Amount of data queried. 1CU for querying 35GB of data.
    * Timeframe, complexity, and the number of Cold Storage response results of each XQL Cold Storage query.

    When you query Cold Storage data, the rewarmed data is saved in a temporary hot storage cache that is available for subsequent queries on the same time range at no additional cost. The rewarmed data is available in the cache for 24 hours, and on each re-query, the cached data is extended for 24 hours, for up to 7 days.

### Note
The CU consumption of cold storage queries is based on the number of days in the query time frame. For example, when querying 1 hour of a specific day, the CU of querying this entire day is consumed. When querying 1 hour that extends past 2 days, such as from 23:50 to 00:50 of the following day, the CU of querying these two days is consumed.

**Note:**
### Important

Agentic and LLM information is shown only for informational purposes and does not currently consume compute units.
