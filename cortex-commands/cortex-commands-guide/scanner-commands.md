---
tags:
  - cortex-xsiam
  - cortex-xdr
  - cortex-cloud
  - cortex-cloud-runtime
  - cortex-cloud-posture
  - cortex-agentix
---

# Scanner commands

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

<details>

<summary>Arguments</summary>

| Argument Name         | Description                                                                                                                                   | Required |
| --------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| repository\_ids       | A comma-separated list of repository asset IDs to configure scanners for.                                                                     | Required |
| enable\_scanners      | A comma-separated list of scanners to enable. Possible values are: SECRETS, IAC, SCA.                                                         | Optional |
| disable\_scanners     | A comma-separated list of scanners to disable. Possible values are: SECRETS, IAC, SCA.                                                        | Optional |
| secret\_validation    | Whether to enable live validation of discovered secrets. Relevant only when the SECRETS scanner is enabled. Possible values are: true, false. | Optional |
| pr\_scanning          | Whether to enable scanning on pull requests. Possible values are: true, false.                                                                | Optional |
| block\_on\_error      | Whether to block deployment when a scanner errors. Possible values are: true, false.                                                          | Optional |
| tag\_resource\_blocks | Whether to enable tagging of resource blocks. Possible values are: true, false.                                                               | Optional |
| tag\_module\_blocks   | Whether to enable tagging of module blocks. Possible values are: true, false.                                                                 | Optional |
| exclude\_paths        | A comma-separated list of file paths to exclude from scanning.                                                                                | Optional |

</details>

<details>

<summary>Outputs</summary>

**Core.ScannerConfiguration.RepositoryID** _string_

The repository asset ID.

**Core.ScannerConfiguration.Status** _string_

The configuration update result: "updated" or "failed".

**Core.ScannerConfiguration.Error** _string_

The error message when the update failed.

</details>
