---
tags:
  - cortex-xsiam
  - cortex-xdr
  - cortex-cloud
  - cortex-cloud-runtime
  - cortex-cloud-posture
  - cortex-agentix
---

# XQL library commands

* [getXQLLibraries](#getxqllibraries)
* [createXQLLibraries](#createxqllibraries)
* [deleteXQLLibraries](#deletexqllibraries)

### getXQLLibraries

***

Gets a list of saved XQL library queries. XQL library queries are reusable named queries that can be referenced from other XQL queries.

**Required licenses**

This command is available with any Cortex XSIAM, Cortex XDR, and Cortex Cloud licenses.

<details>

<summary>Arguments</summary>

| Argument Name    | Description                                                                                                   | Required |
| ---------------- | ------------------------------------------------------------------------------------------------------------- | -------- |
| extra\_data      | Whether to include extra data in the response. possible values: true, false Possible values are: true, false. | Optional |
| xql\_query\_name | The name of the XQL query to retrieve.                                                                        | Optional |
| xql\_query\_tag  | The tag of the XQL query to retrieve.                                                                         | Optional |

</details>

<details>

<summary>Outputs</summary>

**Core.xqlLibraries.xql\_query\_name** _string_

The name of the XQL query.

**Core.xqlLibraries.xql\_query** _string_

The XQL query content.

**Core.xqlLibraries.xql\_query\_tags** _string_

The tags of the XQL query.

</details>

### createXQLLibraries

***

Creates and saves an XQL library query, a reusable named query that can be referenced from other XQL queries.

**Required licenses**

This command is available with any Cortex XSIAM, Cortex XDR, and Cortex Cloud licenses.

<details>

<summary>Arguments</summary>

| Argument Name      | Description                                                                                          | Required |
| ------------------ | ---------------------------------------------------------------------------------------------------- | -------- |
| override\_existing | Whether to override existing queries. possible values: true, false Possible values are: true, false. | Optional |
| xql\_query         | The XQL query content.                                                                               | Required |
| xql\_query\_name   | The name of the XQL query.                                                                           | Required |
| xql\_query\_tag    | The tag of the XQL query.                                                                            | Optional |

</details>

There are no outputs for this command.

### deleteXQLLibraries

***

Deletes a saved XQL library query. Any other query still referencing the deleted library query will fail.

**Required licenses**

This command is available with any Cortex XSIAM, Cortex XDR, and Cortex Cloud licenses.

<details>

<summary>Arguments</summary>

| Argument Name    | Description                          | Required |
| ---------------- | ------------------------------------ | -------- |
| xql\_query\_name | The name of the XQL query to delete. | Optional |
| xql\_query\_tag  | The tag of the XQL query to delete.  | Optional |

</details>

There are no outputs for this command.
