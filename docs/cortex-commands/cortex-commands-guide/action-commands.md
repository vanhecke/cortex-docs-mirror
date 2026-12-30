# Action commands

Path: Cortex Commands Guide > Action commands
Source: https://cortex-docs.paloaltonetworks.com/cortex-commands-guide/cortex-commands-guide/action-commands
Products: cortex-xsiam, cortex-xdr, cortex-cloud, cortex-cloud-runtime, cortex-cloud-posture, cortex-agentix
* [getActionStatus](#getactionstatus)
* [retrieveFileDetails](#retrievefiledetails)

### getActionStatus

***

Retrieves the status of an action by its action ID. Returns per-endpoint status and error details if applicable.

**Required licenses**

This command requires one of the following licenses:

* Cortex XSIAM Premium/Enterprise
* Cortex XDR (all licenses)
* Cloud Runtime Security

**Arguments**

| Argument Name | Description | Required |
| --- | --- | --- |
| action_id | A comma-separated list of action IDs to query. | Required |

**Outputs**

**Core.GetActionStatus.action_id** _number_

The specified action ID.

**Core.GetActionStatus.endpoint_id** _string_

Endpoint ID.

**Core.GetActionStatus.status** _string_

The status of the specific endpoint ID.

**Core.GetActionStatus.error_description** _string_

Description of the error if the action failed.

### retrieveFileDetails

***

Returns file retrieval details for a completed file retrieval action. Use getActionStatus first to verify the action completed successfully.

**Required licenses**

This command requires one of the following licenses:

* Cortex XSIAM Premium/Enterprise
* Cortex XDR (all licenses)
* Cloud Runtime Security

**Arguments**

| Argument Name | Description | Required |
| --- | --- | --- |
| action_id | A comma-separated list of action IDs to retrieve file details for. | Required |

**Outputs**

**File.Size** _number_

The size of the file.

**File.SHA1** _string_

The SHA1 hash of the file.

**File.SHA256** _string_

The SHA256 hash of the file.

**File.Name** _string_

The name of the file.

**File.SSDeep** _string_

The SSDeep hash of the file.

**File.EntryID** _string_

The entry ID of the file.

**File.Info** _string_

File information.

**File.Type** _string_

The file type.

**File.MD5** _string_

The MD5 hash of the file.

**File.Extension** _string_

The file extension.
