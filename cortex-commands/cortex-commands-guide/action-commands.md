---
tags:
  - cortex-xsiam
  - cortex-xdr
  - cortex-cloud
  - cortex-cloud-runtime
  - cortex-cloud-posture
  - cortex-agentix
---

# Action commands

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

<details>

<summary>Arguments</summary>

| Argument Name | Description                                    | Required |
| ------------- | ---------------------------------------------- | -------- |
| action\_id    | A comma-separated list of action IDs to query. | Required |

</details>

<details>

<summary>Outputs</summary>

**Core.GetActionStatus.action\_id** _number_

The specified action ID.

**Core.GetActionStatus.endpoint\_id** _string_

Endpoint ID.

**Core.GetActionStatus.status** _string_

The status of the specific endpoint ID.

**Core.GetActionStatus.error\_description** _string_

Description of the error if the action failed.

</details>

### retrieveFileDetails

***

Returns file retrieval details for a completed file retrieval action. Use getActionStatus first to verify the action completed successfully.

**Required licenses**

This command requires one of the following licenses:

* Cortex XSIAM Premium/Enterprise
* Cortex XDR (all licenses)
* Cloud Runtime Security

<details>

<summary>Arguments</summary>

| Argument Name | Description                                                        | Required |
| ------------- | ------------------------------------------------------------------ | -------- |
| action\_id    | A comma-separated list of action IDs to retrieve file details for. | Required |

</details>

<details>

<summary>Outputs</summary>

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

</details>
