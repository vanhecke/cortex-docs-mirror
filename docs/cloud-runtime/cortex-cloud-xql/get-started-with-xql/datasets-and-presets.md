# Datasets and presets

Path: Cortex Cloud Runtime Security > Cortex Cloud XQL > Get started with XQL > Datasets and presets
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/cortex-cloud-xql/get-started-with-xql/datasets-and-presets
Products: cortex-cloud-runtime, cortex-cloud
Summary: The Cortex Query Language supports built-in datasets, custom datasets, and presets.
Every Cortex Query Language (XQL) dataset query begins by identifying a data source that the query will run against. Each data source has a unique name, and a series of fields. Your query specifies the data source, and then provides stages that identify fields of interest and perform operations against those fields.

You can query against either datasets or [Presets](#UUID-ef3b0928-a9d5-7090-d4f5-4f939c77ce54_presets) in a dataset query. XQL supports using different languages for dataset and field names. In addition, the dataset formats supported are dependent on the data retention offerings available in Cortex Cloud according to whether you want to query hot storage (default) or cold storage. For more information, see .

**Datasets**

The standard, built-in data source that is available in every Cortex Cloud instance is the `xdr_data` dataset. This is a very large dataset with many available fields. For more information about this dataset, see [Cortex XQL Schema Reference](https://docs-cortex.paloaltonetworks.com/r/Cortex-XQL-Schema-Reference-Guide/Introduction). Cortex Query Language (XQL) supports using different languages for dataset and field names. In addition, the dataset formats supported are dependent on the data retention offerings available in Cortex Cloud according to whether you want to query hot storage (default) or cold storage. For more information, see XQL Language Structure.

This dataset is comprised of both raw Endpoint Detection and Response (EDR) events reported by the Cortex Cloud agent, and of logs from different sources such as third-party logs. To help you investigate events more efficiently, Cortex Cloud also stitches these logs and events together into common schemas called stories. These stories are available using the Cortex Cloud [Presets](#UUID-ef3b0928-a9d5-7090-d4f5-4f939c77ce54_presets).


## Parts

- [Part 2](datasets-and-presets--02-building-queries-in-xql.md)
- [Part 3](datasets-and-presets--03-preset-optimization-principles.md)
