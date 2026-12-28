---
tags:
  - cortex-xsiam
  - cortex-xdr
  - cortex-cloud
  - cortex-cloud-runtime
  - cortex-cloud-posture
  - cortex-agentix
---

# War Room commands

* [createWarRoomEntry](#createwarroomentry)

### createWarRoomEntry

***

Creates a war room entry for the specified issues and/or cases. At least one of 'issue\_id' or 'case\_id' must be provided.

**Required Licenses**

This command is available with any Cortex XSIAM, Cortex XDR, and Cortex Cloud licenses.

<details>

<summary>Arguments</summary>

| Argument Name | Description                                                                 | Required |
| ------------- | --------------------------------------------------------------------------- | -------- |
| issue\_ids    | A comma-separated list of issue IDs for which to create the war room entry. | Optional |
| case\_ids     | A comma-separated list of case IDs for which to create the war room entry.  | Optional |
| content       | The content for the war room entry.                                         | Required |

</details>

<details>

<summary>Outputs</summary>

**Core.CortexCreateWarRoomEntry.result** _string_

The entry IDs created successfully.

**Core.CortexCreateWarRoomEntry.errors** _string_

A list of errors that occurred during the operation.

</details>
