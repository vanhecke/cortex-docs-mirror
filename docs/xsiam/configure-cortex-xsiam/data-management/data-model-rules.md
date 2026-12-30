# Data Model Rules

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Data management > Data Model Rules
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/data-management/data-model-rules
Products: cortex-xsiam, parsing-and-mapping
Summary: Map source data to the Cortex XSIAM data model using default or custom rules.
### What are Data Model Rules?

> **Warning:** #### Prerequisite
>
> **Warning:** Data Model Rules require **View/Edit** RBAC permissions for **Data Management** (under **Configurations** → **Data Management**), which are the same permissions required for Dataset Management, Parsing Rules, and Event Forwarding.

Cortex XSIAM enables you to map your logs into a single, unified data model. This data model provides a consolidated schema and a simpler way to interact with your data, regardless of its source or dataset. To familiarize yourself with the data model schema, see XSIAM Data Model Schema.

You can map your data to the data model using Data Model Rules, either by using the Default Rules that are automatically added when installing Content Packages from the Marketplace, or by creating user-defined rules. You create rules with the Data Model Rules editor, which enables you to do the following:

* Map 3^(rd) party data to a consolidated schema with predefined data types.
* Enjoy auto-complete and mapping suggestions.
* Map multiple queryable datasets to the data model.

### Data Model Rule characteristics

* **One-to-one mapping**: Each Data Model Rule is mapped between one dataset and the data model.
* **XQL processing**: A Data Model Rule takes rows from a dataset to use as an input, performs an arbitrary number of transformations and modifications on each column in the dataset using Cortex Query Language (XQL), and then returns the normalized rows with the corresponding data model’s schema.
* **Execution modes**:
  * **On-read (Regular mode)**: Applied every time a query is executed. This is the standard behavior where data model rules are computed at query time.
  * **On-write (Accelerated mode)**: Applied at ingestion time. Results are saved into a persistent copy, significantly improving performance.

### Modeling acceleration (XDM on-write)

Cortex XSIAM supports modeling acceleration (XDM on-write), which allows you to execute your Data Model rules at ingestion time instead of query time (on-read). By pre-modeling and persisting your data as it is ingested, Cortex XSIAM eliminates query execution overhead and stores query-ready data, delivering query speeds comparable to querying raw datasets.

Modeling acceleration is self-service and can be enabled or disabled per dataset or in bulk directly from **Dataset Management** (**Configurations** → **Data Management** → **Dataset Management**). You can also configure default acceleration behavior for newly created datasets, and accelerate the `xdr_data` dataset (the 60 globally most-used XDM fields) alongside raw datasets.

**Core Principles**:

* **High-speed queries**: The primary objective is to provide significant performance acceleration for XDM queries (`datamodel` queries). Accelerated queries typically run nearly as fast as raw-schema queries, capped at 20% slower.
* **No migration**: Accelerated modeling works on top of your existing datasets, Data Model rules (default or user-defined), and Cortex Query Language (XQL) queries. No data or content change is required.
* **Opt-in design**: Modeling acceleration is an opt-in feature, allowing you to choose which datasets to accelerate while ensuring a consistent experience for your existing content. By default, `datamodel` queries continue to execute in regular (on-read) mode. To utilize the accelerated, pre-modeled copy of your data, you must explicitly include the `config modeling_mode = accelerated` stage in your query.

For more information on prerequisites, configuration, query syntax, and monitoring, see [Accelerated Cortex Data Modeling](data-model-rules/accelerated-cortex-data-modeling.md).
