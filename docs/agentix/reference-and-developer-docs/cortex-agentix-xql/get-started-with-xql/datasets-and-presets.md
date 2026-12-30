# Datasets

Path: Cortex AgentiX Documentation > Reference and Developer Docs > Cortex AgentiX XQL > Get started with XQL > Datasets
Source: https://cortex-docs.paloaltonetworks.com/cortex-agentix/reference-and-developer-docs/cortex-agentix-xql/get-started-with-xql/datasets-and-presets
Products: cortex-agentix
Summary: Use XQL datasets to query security data in Cortex AgentiX.
Every Cortex Query Language (XQL) dataset query begins by identifying a data source that the query will run against. Each data source has a unique name and a series of fields. Your query specifies the data source, and then provides stages that identify fields of interest and perform operations against those fields.

XQL supports using different languages for dataset and field names. For more information, see [XQL Language Structure](xql-language-structure.md).

The standard, built-in dataset available in every Cortex AgentiX tenant is `xdr_data`, which is the default dataset for dataset queries.

## Building queries in XQL

When building queries in XQL, keep the following in mind about datasets:

* Use the `dataset` keyword to specify a dataset in your query.
* Create custom datasets using the `target` stage.
* Dataset names can use uppercase characters, but in queries, dataset names are always treated as if they are lowercase. In addition, dataset names are supported using different languages, numbers (**`0-9`**), and underscores (**`_`**). However, underscores cannot be the first character.
* Upon ingestion, all fields are retained, even fields with a null value. You can also use XQL to query parsing rules for null values.
* Schema changes to datasets may not be reflected in the autocomplete suggestions and deﬁnitions as you type the XQL query in real time and can appear with a slight delay.

## Available datasets

For the datasets that Cortex AgentiX generates about its own cases, issues, playbooks, rules, metrics, and health, see [System datasets](datasets-and-presets/system-datasets.md).
