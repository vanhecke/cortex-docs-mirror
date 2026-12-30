# Datasets and presets

Path: Cortex Cloud Posture Management > Cortex Cloud XQL > Get started with XQL > Datasets and presets
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/cortex-cloud-xql/get-started-with-xql/datasets-and-presets
Products: cortex-cloud-posture, cortex-cloud
Summary: The Cortex Query Language supports built-in datasets, custom datasets, and presets.
Every Cortex Query Language (XQL) dataset query begins by identifying a data source that the query will run against. Each data source has a unique name, and a series of fields. Your query specifies the data source, and then provides stages that identify fields of interest and perform operations against those fields.

You can query against either datasets or Presets in a dataset query. XQL supports using different languages for dataset and field names. In addition, the dataset formats supported are dependent on the data retention offerings available in Cortex Cloud according to whether you want to query hot storage (default) or cold storage. For more information, see .

**Datasets**

The standard, built-in data source that is available in every Cortex Cloud instance is the `xdr_data` dataset. This is a very large dataset with many available fields. For more information about this dataset, see Cortex XQL Schema Reference. Cortex Query Language (XQL) supports using different languages for dataset and field names. In addition, the dataset formats supported are dependent on the data retention offerings available in Cortex Cloud according to whether you want to query hot storage (default) or cold storage. For more information, see XQL Command Reference Guide.

This dataset is comprised of both raw Endpoint Detection and Response (EDR) events reported by the Cortex Cloud agent, and of logs from different sources such as third-party logs. To help you investigate events more efficiently, Cortex Cloud also stitches these logs and events together into common schemas called stories. These stories are available using the Cortex Cloud Presets.


## Parts

- [Part 2](datasets-and-presets--02-building-queries-in-xql.md)
- [Part 3](datasets-and-presets--03-part-3.md)
- [Part 4](datasets-and-presets--04-part-4.md)
- [Part 5](datasets-and-presets--05-preset-optimization-principles.md)
