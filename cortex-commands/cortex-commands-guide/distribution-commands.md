---
tags:
  - cortex-xsiam
  - cortex-xdr
  - cortex-cloud
  - cortex-cloud-runtime
  - cortex-cloud-posture
  - cortex-agentix
---

# Distribution commands

* [getDistributionStatus](#getdistributionstatus)
* [getDistributionURL](#getdistributionurl)
* [getDistributionVersions](#getdistributionversions)
* [createDistribution](#createdistribution)
* [deleteDistribution](#deletedistribution)

### getDistributionStatus

***

Retrieves the creation status of one or more agent installers (distributions), such as in progress, completed, or failed.

**Required licenses**

This command requires one of the following licenses:

* Cortex XSIAM Premium/Enterprise
* Cortex XDR (all licenses)
* Cloud Runtime Security

<details>

<summary>Arguments</summary>

| Argument Name     | Description                                 | Required |
| ----------------- | ------------------------------------------- | -------- |
| distribution\_ids | A comma-separated list of distribution IDs. | Required |

</details>

<details>

<summary>Outputs</summary>

**Core.Distribution.id** _string_

The distribution ID.

**Core.Distribution.status** _string_

The status of the distribution.

</details>

### getDistributionURL

***

Downloads an agent installer (distribution) package and returns it as a file entry in the War Room. Use the getDistributionStatus command to verify that the distribution creation process has been completed and is ready for download.

**Required licenses**

This command requires one of the following licenses:

* Cortex XSIAM Premium/Enterprise
* Cortex XDR (all licenses)
* Cloud Runtime Security

<details>

<summary>Arguments</summary>

| Argument Name    | Description                                                                              | Required |
| ---------------- | ---------------------------------------------------------------------------------------- | -------- |
| distribution\_id | The ID of the distribution.                                                              | Required |
| package\_type    | The package type to download. Possible values are: upgrade, sh, rpm, deb, pkg, x86, x64. | Required |

</details>

There are no outputs for this command.

### getDistributionVersions

***

Retrieves the list of agent versions available per operating system for creating a new agent installer (distribution).

**Required licenses**

This command requires one of the following licenses:

* Cortex XSIAM Premium/Enterprise
* Cortex XDR (all licenses)
* Cloud Runtime Security

There are no input arguments for this command.

<details>

<summary>Outputs</summary>

**Core.DistributionVersions.windows** _string_

Available Windows agent versions.

**Core.DistributionVersions.linux** _string_

Available Linux agent versions.

**Core.DistributionVersions.macos** _string_

Available macOS agent versions.

</details>

### createDistribution

***

Creates an agent installer (also known as a distribution) used to deploy or upgrade the agent on endpoints, and polls until creation completes. The returned distribution ID can be used with getDistributionURL to download the installer.

**Required licenses**

This command requires one of the following licenses:

* Cortex XSIAM Premium/Enterprise
* Cortex XDR (all licenses)
* Cloud Runtime Security

{% hint style="info" %}
### Note

This is a polling command.
{% endhint %}

<details>

<summary>Arguments</summary>

| Argument Name         | Description                                                                                 | Required |
| --------------------- | ------------------------------------------------------------------------------------------- | -------- |
| name                  | Name of the installation package.                                                           | Required |
| platform              | Platform for the installation package. Possible values are: windows, linux, macos, android. | Required |
| package\_type         | Type of installation package. Possible values are: standalone, upgrade.                     | Required |
| agent\_version        | Agent version. Required for every platform except android.                                  | Optional |
| description           | Free-text description of the distribution.                                                  | Optional |
| interval\_in\_seconds | Interval in seconds between each poll. Default is 20 seconds.                               | Optional |
| timeout\_in\_seconds  | Polling timeout in seconds. Default is 300 seconds.                                         | Optional |

</details>

<details>

<summary>Outputs</summary>

**Core.Distribution.id** _string_

The ID of the created distribution.

**Core.Distribution.name** _string_

The name of the distribution.

**Core.Distribution.platform** _string_

The platform for which the distribution was created.

**Core.Distribution.package\_type** _string_

The package type of the distribution.

**Core.Distribution.agent\_version** _string_

The agent version baked into the distribution.

**Core.Distribution.description** _string_

The description of the distribution.

</details>

### deleteDistribution

***

Deletes an agent installer (also known as a distribution). This does not affect endpoints where the agent has already been installed.

**Required licenses**

This command requires one of the following licenses:

* Cortex XSIAM Premium/Enterprise
* Cortex XDR (all licenses)
* Cloud Runtime Security

<details>

<summary>Arguments</summary>

| Argument Name    | Description                           | Required |
| ---------------- | ------------------------------------- | -------- |
| distribution\_id | The ID of the distribution to delete. | Required |

</details>

There are no outputs for this command.
