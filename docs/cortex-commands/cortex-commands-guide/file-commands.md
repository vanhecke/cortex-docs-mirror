# File commands

Path: Cortex Commands Guide > File commands
Source: https://cortex-docs.paloaltonetworks.com/cortex-commands-guide/cortex-commands-guide/file-commands
Products: cortex-xsiam, cortex-xdr, cortex-cloud, cortex-cloud-runtime, cortex-cloud-posture, cortex-agentix
* [quarantineFile](#quarantinefile)
* [getFileQuarantineStatus](#getfilequarantinestatus)
* [reportIncorrectWildfire](#reportincorrectwildfire)
* [restoreFile](#restorefile)

### quarantineFile

***

Quarantines a file on selected endpoints, moving it to an isolated location so it can no longer run. You can select up to 1000 endpoints. Use restoreFile to reverse this action.

Note: This is a polling command. / This command has a quick action: Quarantine File.

**Required licenses**

This command requires one of the following licenses:

* Cortex XSIAM Premium/Enterprise
* Cortex XDR (all licenses)
* Cloud Runtime Security

**Arguments**

| Argument Name | Description | Required |
| --- | --- | --- |
| endpoint_ids | A comma-separated list of endpoint IDs. | Required |
| file_path | String that represents the path of the file to quarantine. | Required |
| file_hash | String that represents the file's hash. Must be a valid SHA256 hash. | Required |
| case_id | Links the response action to the case that triggered it. | Optional |
| interval_in_seconds | Interval in seconds between each poll. | Optional |
| timeout_in_seconds | Polling timeout in seconds. | Optional |

**Outputs**

**Core.quarantineFiles.actionIds.endpointIdList** _string_

The list of endpoint IDs where the file was quarantined.

**Core.quarantineFiles.actionIds.filePath** _string_

The path of the quarantined file.

**Core.quarantineFiles.actionIds.fileHash** _string_

The hash of the quarantined file.

**Core.quarantineFiles.actionIds.actionId** _number_

The action ID of the quarantine request.

### getFileQuarantineStatus

***

Retrieves the quarantine status for a specific file on an endpoint.

**Required licenses**

This command requires one of the following licenses:

* Cortex XSIAM Premium/Enterprise
* Cortex XDR (all licenses)
* Cloud Runtime Security

**Arguments**

| Argument Name | Description | Required |
| --- | --- | --- |
| endpoint_id | The endpoint ID. | Required |
| file_hash | The file hash. Must be a valid SHA256 hash. | Required |
| file_path | The file path. | Required |

**Outputs**

**Core.QuarantineFiles.status.status** _unknown_

The quarantine status of the file.

**Core.QuarantineFiles.status.endpointId** _string_

The endpoint ID where the file is quarantined.

**Core.QuarantineFiles.status.filePath** _string_

The path of the quarantined file.

**Core.QuarantineFiles.status.fileHash** _string_

The hash of the quarantined file.

### reportIncorrectWildfire

***

Reports an incorrect WildFire verdict for a file hash.

**Required licenses**

This command requires one of the following licenses:

* Cortex XSIAM Premium/Enterprise
* Cortex XDR (all licenses)
* Cloud Runtime Security

**Arguments**

| Argument Name | Description | Required |
| --- | --- | --- |
| file_hash | The SHA256 hash of the file to report. | Required |
| new_verdict | The corrected verdict for the file. Possible values are: benign, malware. | Required |
| reason | The reason for reporting the incorrect verdict. | Required |
| email | The reporter's email address. | Required |

**Outputs**

**Core.WildFire.file_hash** _string_

String that represents the file's hash.

**Core.WildFire.new_verdict** _string_

The new verdict of the file.

### restoreFile

***

Restores a previously quarantined file on the requested endpoints, returning it to its original location. If no endpoint_id is provided, the file is restored on all endpoints where it was quarantined.

> **Note:** ## Note
>
> **Note:** This is a polling command.
>
> **Note:** This command has a quick action: Restore File From Quarantine.

**Required licenses**

This command requires one of the following licenses:

* Cortex XSIAM Premium/Enterprise
* Cortex XDR (all licenses)
* Cloud Runtime Security

**Arguments**

| Argument Name | Description | Required |
| --- | --- | --- |
| file_hash | String that represents the file in hash. Must be a valid SHA256 hash. | Required |
| endpoint_id | String that represents the endpoint ID. If not provided, the request will run restore on all endpoints which relate to the quarantined file. | Optional |
| case_id | Links the response action to the case that triggered it. | Optional |
| interval_in_seconds | Interval in seconds between each poll. | Optional |
| timeout_in_seconds | Polling timeout in seconds. | Optional |

**Outputs**

**Core.restoredFiles.actionId** _number_

The action ID of the restore request.
