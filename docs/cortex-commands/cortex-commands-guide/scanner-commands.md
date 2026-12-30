# Scanner commands

Path: Cortex Commands Guide > Scanner commands
Source: https://cortex-docs.paloaltonetworks.com/cortex-commands-guide/cortex-commands-guide/scanner-commands
Products: cortex-xsiam, cortex-xdr, cortex-cloud, cortex-cloud-runtime, cortex-cloud-posture, cortex-agentix
* [enableScanners](#enablescanners)

### enableScanners

***

Enables or disables source-code scanners and updates their scan configuration for one or more repositories.

**Required licenses**

This command requires one of the following licenses with the Application Security add-on:

* Cortex XSIAM Premium
* Cortex XDR EP Cloud
* Cloud Runtime Security
* Cloud Posture Security

**Arguments**

| Argument Name | Description | Required |
| --- | --- | --- |
| repository_ids | A comma-separated list of repository asset IDs to configure scanners for. | Required |
| enable_scanners | A comma-separated list of scanners to enable. Possible values are: SECRETS, IAC, SCA. | Optional |
| disable_scanners | A comma-separated list of scanners to disable. Possible values are: SECRETS, IAC, SCA. | Optional |
| secret_validation | Whether to enable live validation of discovered secrets. Relevant only when the SECRETS scanner is enabled. Possible values are: true, false. | Optional |
| pr_scanning | Whether to enable scanning on pull requests. Possible values are: true, false. | Optional |
| block_on_error | Whether to block deployment when a scanner errors. Possible values are: true, false. | Optional |
| tag_resource_blocks | Whether to enable tagging of resource blocks. Possible values are: true, false. | Optional |
| tag_module_blocks | Whether to enable tagging of module blocks. Possible values are: true, false. | Optional |
| exclude_paths | A comma-separated list of file paths to exclude from scanning. | Optional |

**Outputs**

**Core.ScannerConfiguration.RepositoryID** _string_

The repository asset ID.

**Core.ScannerConfiguration.Status** _string_

The configuration update result: "updated" or "failed".

**Core.ScannerConfiguration.Error** _string_

The error message when the update failed.
