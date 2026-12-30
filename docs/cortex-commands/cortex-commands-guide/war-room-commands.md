# War Room commands

Path: Cortex Commands Guide > War Room commands
Source: https://cortex-docs.paloaltonetworks.com/cortex-commands-guide/cortex-commands-guide/war-room-commands
Products: cortex-xsiam, cortex-xdr, cortex-cloud, cortex-cloud-runtime, cortex-cloud-posture, cortex-agentix
* [createWarRoomEntry](#createwarroomentry)

### createWarRoomEntry

***

Creates a war room entry for the specified issues and/or cases. At least one of 'issue_id' or 'case_id' must be provided.

**Required Licenses**

This command is available with any Cortex XSIAM, Cortex XDR, and Cortex Cloud licenses.

**Arguments**

| Argument Name | Description | Required |
| --- | --- | --- |
| issue_ids | A comma-separated list of issue IDs for which to create the war room entry. | Optional |
| case_ids | A comma-separated list of case IDs for which to create the war room entry. | Optional |
| content | The content for the war room entry. | Required |

**Outputs**

**Core.CortexCreateWarRoomEntry.result** _string_

The entry IDs created successfully.

**Core.CortexCreateWarRoomEntry.errors** _string_

A list of errors that occurred during the operation.
