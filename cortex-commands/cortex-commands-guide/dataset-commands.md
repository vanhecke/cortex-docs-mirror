---
tags:
  - cortex-xsiam
  - cortex-xdr
  - cortex-cloud
  - cortex-cloud-runtime
  - cortex-cloud-posture
  - cortex-agentix
---

# Dataset commands

* [getDatasetsManagement](#getdatasetsmanagement)

### getDatasetsManagement

***

Returns a list of datasets, optionally filtered by name.

**Required licenses**

This command is available with any Cortex XSIAM, Cortex XDR, and Cortex Cloud licenses.

<details>

<summary>Arguments</summary>

| Argument Name | Description                                                                                                                    | Required |
| ------------- | ------------------------------------------------------------------------------------------------------------------------------ | -------- |
| dataset\_name | Filter to return only datasets whose name contains this value. If not provided, all datasets are returned.                     | Optional |
| limit         | The maximum number of datasets to return. Ignored when 'all\_results' is true. Default is 50.                                  | Optional |
| all\_results  | Whether to return all results. When true, the 'limit' argument is ignored. Possible values are: true, false. Default is false. | Optional |

</details>

<details>

<summary>Outputs</summary>

**Core.Datasets.name** _string_

The name of the dataset.

**Core.Datasets.id** _number_

The unique identifier of the dataset.

**Core.Datasets.type** _string_

The type of the dataset (e.g. SYSTEM, RAW).

**Core.Datasets.is\_active** _string_

Whether the dataset is active.

**Core.Datasets.is\_visible** _string_

Whether the dataset is visible.

**Core.Datasets.data\_tier** _string_

The data tier of the dataset.

**Core.Datasets.created\_by** _string_

The creator of the dataset.

**Core.Datasets.created\_at** _number_

The creation timestamp (epoch milliseconds).

**Core.Datasets.modified\_at** _number_

The last modification timestamp (epoch milliseconds).

</details>
