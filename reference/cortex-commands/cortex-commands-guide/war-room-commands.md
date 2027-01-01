# War Room commands
Applies to: XSIAM XDR CLOUD CLOUD-RT CLOUD-PM AGENTIX
src: cortex-commands-guide/cortex-commands-guide/war-room-commands

* createWarRoomEntry

### createWarRoomEntry

Creates a war room entry for the specified issues and/or cases. At least one of 'issue\_id' or 'case\_id' must be provided.

**Required Licenses**

[shared B0064]

**Arguments**

| Argument Name | Description | Required |
|---|---|---|
| issue\_ids | A comma-separated list of issue IDs for which to create the war room entry. | Optional |
| case\_ids | A comma-separated list of case IDs for which to create the war room entry. | Optional |
| content | The content for the war room entry. | Required |

**Outputs**

**Core.CortexCreateWarRoomEntry.result** _string_

The entry IDs created successfully.

**Core.CortexCreateWarRoomEntry.errors** _string_

A list of errors that occurred during the operation.
