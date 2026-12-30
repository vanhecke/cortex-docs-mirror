# Dataset commands

Path: Cortex Commands Guide > Dataset commands
Source: https://cortex-docs.paloaltonetworks.com/cortex-commands-guide/cortex-commands-guide/dataset-commands
Products: cortex-xsiam, cortex-xdr, cortex-cloud, cortex-cloud-runtime, cortex-cloud-posture, cortex-agentix
* [getDatasetsManagement](#getdatasetsmanagement)

### getDatasetsManagement

***

Returns a list of datasets, optionally filtered by name.

**Required licenses**

This command is available with any Cortex XSIAM, Cortex XDR, and Cortex Cloud licenses.

**Arguments**

| Argument Name | Description | Required |
| --- | --- | --- |
| dataset_name | Filter to return only datasets whose name contains this value. If not provided, all datasets are returned. | Optional |
| limit | The maximum number of datasets to return. Ignored when 'all_results' is true. Default is 50. | Optional |
| all_results | Whether to return all results. When true, the 'limit' argument is ignored. Possible values are: true, false. Default is false. | Optional |

**Outputs**

**Core.Datasets.name** _string_

The name of the dataset.

**Core.Datasets.id** _number_

The unique identifier of the dataset.

**Core.Datasets.type** _string_

The type of the dataset (e.g. SYSTEM, RAW).

**Core.Datasets.is_active** _string_

Whether the dataset is active.

**Core.Datasets.is_visible** _string_

Whether the dataset is visible.

**Core.Datasets.data_tier** _string_

The data tier of the dataset.

**Core.Datasets.created_by** _string_

The creator of the dataset.

**Core.Datasets.created_at** _number_

The creation timestamp (epoch milliseconds).

**Core.Datasets.modified_at** _number_

The last modification timestamp (epoch milliseconds).
