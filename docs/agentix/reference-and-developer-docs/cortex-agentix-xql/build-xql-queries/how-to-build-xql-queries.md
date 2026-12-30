# How to build XQL queries

Path: Cortex AgentiX Documentation > Reference and Developer Docs > Cortex AgentiX XQL > Build XQL queries > How to build XQL queries
Source: https://cortex-docs.paloaltonetworks.com/cortex-agentix/reference-and-developer-docs/cortex-agentix-xql/build-xql-queries/how-to-build-xql-queries
Products: cortex-agentix
Summary: Build XQL queries with Query Builder in Cortex AgentiX.
The Cortex Query Language (XQL) enables you to query data ingested into Cortex AgentiX to investigate and analyze security data. To help you create an eﬀective XQL query with the proper syntax, the query ﬁeld in the user interface provides suggestions and deﬁnitions as you type.

XQL forms queries in stages. Each stage performs a specific query operation and is separated by a pipe character (|). Queries require a dataset, or data source, to run against. You can either query the Cortex Data Model (XDM) or you can query specific datasets. In a dataset query, unless otherwise specified, the query runs against the default dataset, **`xdr_data`**. In XDM queries, you must specify the dataset mapped to the XDM that you want to run your query against.

**Which datasets are mapped to XDM?**

The Cortex Query Language (XQL) supports a single Cortex Data Model (XDM), which is a normalized data structure. Datasets are mapped to the XDM in 3 different ways:

1. Automatic default mapping: The **`xdr_data`** dataset is automatically mapped to the XDM with some data mapping exceptions.
2. Out-of-the-box mappings of the datasets as part of the Data Model Rules via the Marketplace. For more information, see [Cortex Marketplace](../../../configure-cortex-agentix/marketplace.md).
3. You can create your own mappings by creating your own Data Model Rules. For more information, see [Data management](../../../configure-cortex-agentix/data-management.md).

For more information on the XDM Schema, specifically the fields, fieldsets, fields designated as ENUMS (CONST), and aliases, see the Cortex XSIAM Data Model Schema Guide.

<details>

<summary>XDM query syntax</summary>

The basic syntax structure for querying the Cortex Data Model (XDM) is either:

```sql
datamodel dataset in (<dataset_name>,...) …
    | <STAGE> ...
    | <STAGE> ...
    | <STAGE> ...
```

or

```sql
datamodel dataset = <dataset_name> …
    | <STAGE> ...
    | <STAGE> ...
    | <STAGE> ...
```

In a query using the **`datamodel`** command, a query runs against the specified datasets, which contain log information ingested by Cortex AgentiX. You can also install Marketplace Content Packs, or map an ingested dataset into the XDM, to query additional datasets.

Adding a wildcard suffix (\*) is supported in the **`<dataset_name>`**, which matches all datasets that are mapped to the data model and begin with the specified text. For example, **`datamodel dataset = xdr*`** or **`datamodel dataset in (xdr*)`**.

When querying the XDM, fields that are not mapped to the XDM are accessible by **`<dataset>.<field>`**. They can be used at any stage of a **`datamodel`** query.

When creating XDM queries, auto-suggestions are available, according to the existing XDM fields.

</details>

<details>

<summary>Dataset query syntax</summary>

In a dataset query, unless otherwise specified, the query runs against the default dataset, `xdr_data`. In a dataset query, if you are running your query against a dataset that has been set as default, there is no need to specify a dataset. Otherwise, specify a dataset in your query. The Dataset Queries lists the available datasets, depending on system configuration.

> **Note:** ### Note
>
> **Note:** * Users with different dataset permissions can receive different results for the same XQL query.
> * An administrator or a user with a predefined user role can create and view queries built with an unknown dataset that currently does not exist in Cortex AgentiX. All other users can only create and view queries built with an existing dataset.
> **Note:** * When you have more than one dataset or lookup, you can change your default dataset by navigating to **Settings** → **Configurations** → **Data Management** → **Dataset Management**, right-click on the appropriate dataset, and select **Set as default**. For more information about setting default datasets, see [Dataset management](../../../configure-cortex-agentix/data-management/dataset-management.md).

The basic syntax structure for querying datasets that are not mapped to the XDM is:

```sql
dataset = <dataset name>
    | <stage1> ...
    | <stage2> ...
    | <stage3> ...
```

or

```sql
dataset in (<dataset name>)
    | <stage1> ...
    | <stage2> ...
    | <stage3> ...
```

Example

```sql
dataset = playbook_runs
```

This query returns every `playbook_runs` record contained in your Cortex AgentiX instance over the time range that you provide to the XQL Search user interface. This can be a large amount of data, which may take a long time to retrieve. You can use a `limit` stage to specify how many records you want to retrieve.

There is no practical limit to the number of stages that you can specify. See Stages in the XQL Command Reference Guide for supported stages.

</details>

**Additional components**

XQL queries can contain different components, such as functions and stages, depending on the type of query you want to build. For a complete list of syntax options and examples, see the XQL Command Reference Guide.
