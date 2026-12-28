---
tags:
  - cortex-xsiam
  - cortex-xdr
  - cortex-cloud
  - cortex-cloud-runtime
  - cortex-cloud-posture
  - cortex-agentix
---

# Analytics commands

* [getCmdAnalyticsPrevalence](#getcmdanalyticsprevalence)
* [getDomainAnalyticsPrevalence](#getdomainanalyticsprevalence)
* [getHashAnalyticsPrevalence](#gethashanalyticsprevalence)
* [getIPAnalyticsPrevalence](#getipanalyticsprevalence)
* [getProcessAnalyticsPrevalence](#getprocessanalyticsprevalence)
* [getRegistryAnalyticsPrevalence](#getregistryanalyticsprevalence)

### getCmdAnalyticsPrevalence

***

Gets the prevalence of one or more process command lines.

**Required licenses**

This command is available with any Cortex XSIAM, Cortex XDR, and Cortex Cloud licenses.

<details>

<summary>Arguments</summary>

| Argument Name          | Description                                      | Required |
| ---------------------- | ------------------------------------------------ | -------- |
| process\_command\_line | A comma-separated list of process command lines. | Required |

</details>

<details>

<summary>Outputs</summary>

**Core.AnalyticsPrevalence.Cmd.process\_command\_line** _string_

The process command line.

**Core.AnalyticsPrevalence.Cmd.value** _boolean_

Whether the item is prevalent.

**Core.AnalyticsPrevalence.Cmd.data.global\_prevalence.value** _unknown_

The prevalence value.

**Core.AnalyticsPrevalence.Cmd.data.global\_prevalence.description** _string_

A description of the prevalence metric.

**Core.AnalyticsPrevalence.Cmd.data.local\_prevalence.value** _unknown_

The prevalence value.

**Core.AnalyticsPrevalence.Cmd.data.local\_prevalence.description** _string_

A description of the prevalence metric.

**Core.AnalyticsPrevalence.Cmd.data.prevalence.value** _unknown_

The prevalence value.

**Core.AnalyticsPrevalence.Cmd.data.prevalence.description** _string_

A description of the prevalence metric.

</details>

### getDomainAnalyticsPrevalence

***

Gets the prevalence of one or more domains.

**Required licenses**

This command is available with any Cortex XSIAM, Cortex XDR, and Cortex Cloud licenses.

<details>

<summary>Arguments</summary>

| Argument Name | Description                             | Required |
| ------------- | --------------------------------------- | -------- |
| domain\_name  | A comma-separated list of domain names. | Required |

</details>

<details>

<summary>Outputs</summary>

**Core.AnalyticsPrevalence.Domain.domain\_name** _string_

The domain name.

**Core.AnalyticsPrevalence.Domain.value** _boolean_

Whether the item is prevalent.

**Core.AnalyticsPrevalence.Domain.data.global\_prevalence.value** _unknown_

The prevalence value.

**Core.AnalyticsPrevalence.Domain.data.global\_prevalence.description** _string_

A description of the prevalence metric.

**Core.AnalyticsPrevalence.Domain.data.local\_prevalence.value** _unknown_

The prevalence value.

**Core.AnalyticsPrevalence.Domain.data.local\_prevalence.description** _string_

A description of the prevalence metric.

**Core.AnalyticsPrevalence.Domain.data.prevalence.value** _unknown_

The prevalence value.

**Core.AnalyticsPrevalence.Domain.data.prevalence.description** _string_

A description of the prevalence metric.

</details>

### getHashAnalyticsPrevalence

***

Gets the prevalence of one or more files, identified by their SHA256 hashes.

**Required licenses**

This command is available with any Cortex XSIAM, Cortex XDR, and Cortex Cloud licenses.

<details>

<summary>Arguments</summary>

| Argument Name | Description                              | Required |
| ------------- | ---------------------------------------- | -------- |
| sha256        | A comma-separated list of SHA256 hashes. | Required |

</details>

<details>

<summary>Outputs</summary>

**Core.AnalyticsPrevalence.Hash.sha256** _string_

The SHA256 hash.

**Core.AnalyticsPrevalence.Hash.value** _boolean_

Whether the item is prevalent.

**Core.AnalyticsPrevalence.Hash.data.global\_prevalence.value** _unknown_

The prevalence value.

**Core.AnalyticsPrevalence.Hash.data.global\_prevalence.description** _string_

A description of the prevalence metric.

**Core.AnalyticsPrevalence.Hash.data.local\_prevalence.value** _unknown_

The prevalence value.

**Core.AnalyticsPrevalence.Hash.data.local\_prevalence.description** _string_

A description of the prevalence metric.

**Core.AnalyticsPrevalence.Hash.data.prevalence.value** _unknown_

The prevalence value.

**Core.AnalyticsPrevalence.Hash.data.prevalence.description** _string_

A description of the prevalence metric.

</details>

### getIPAnalyticsPrevalence

***

Gets the prevalence of one or more IP addresses.

**Required licenses**

This command is available with any Cortex XSIAM, Cortex XDR, and Cortex Cloud licenses.

<details>

<summary>Arguments</summary>

| Argument Name | Description                             | Required |
| ------------- | --------------------------------------- | -------- |
| ip\_address   | A comma-separated list of IP addresses. | Required |

</details>

<details>

<summary>Outputs</summary>

**Core.AnalyticsPrevalence.Ip.ip\_address** _string_

The IP address.

**Core.AnalyticsPrevalence.Ip.value** _boolean_

Whether the item is prevalent.

**Core.AnalyticsPrevalence.Ip.data.global\_prevalence.value** _unknown_

The prevalence value.

**Core.AnalyticsPrevalence.Ip.data.global\_prevalence.description** _string_

A description of the prevalence metric.

**Core.AnalyticsPrevalence.Ip.data.local\_prevalence.value** _unknown_

The prevalence value.

**Core.AnalyticsPrevalence.Ip.data.local\_prevalence.description** _string_

A description of the prevalence metric.

**Core.AnalyticsPrevalence.Ip.data.prevalence.value** _unknown_

The prevalence value.

**Core.AnalyticsPrevalence.Ip.data.prevalence.description** _string_

A description of the prevalence metric.

</details>

### getProcessAnalyticsPrevalence

***

Gets the prevalence of one or more processes, identified by their process names.

**Required licenses**

This command is available with any Cortex XSIAM, Cortex XDR, and Cortex Cloud licenses.

<details>

<summary>Arguments</summary>

| Argument Name | Description                              | Required |
| ------------- | ---------------------------------------- | -------- |
| process\_name | A comma-separated list of process names. | Required |

</details>

<details>

<summary>Outputs</summary>

**Core.AnalyticsPrevalence.Process.process\_name** _string_

The process name.

**Core.AnalyticsPrevalence.Process.value** _boolean_

Whether the item is prevalent.

**Core.AnalyticsPrevalence.Process.data.global\_prevalence.value** _unknown_

The prevalence value.

**Core.AnalyticsPrevalence.Process.data.global\_prevalence.description** _string_

A description of the prevalence metric.

**Core.AnalyticsPrevalence.Process.data.local\_prevalence.value** _unknown_

The prevalence value.

**Core.AnalyticsPrevalence.Process.data.local\_prevalence.description** _string_

A description of the prevalence metric.

**Core.AnalyticsPrevalence.Process.data.prevalence.value** _unknown_

The prevalence value.

**Core.AnalyticsPrevalence.Process.data.prevalence.description** _string_

A description of the prevalence metric.

</details>

### getRegistryAnalyticsPrevalence

***

Gets the prevalence of one or more registry paths, identified by paired key and value names.

**Required licenses**

This command is available with any Cortex XSIAM, Cortex XDR, and Cortex Cloud licenses.

<details>

<summary>Arguments</summary>

| Argument Name | Description                                                                           | Required |
| ------------- | ------------------------------------------------------------------------------------- | -------- |
| key\_name     | A comma-separated list of registry key names. Must be the same length as value\_name. | Required |
| value\_name   | A comma-separated list of registry value names. Must be the same length as key\_name. | Required |

</details>

<details>

<summary>Outputs</summary>

**Core.AnalyticsPrevalence.Registry.key\_name** _string_

The registry key name.

**Core.AnalyticsPrevalence.Registry.value\_name** _string_

The registry value name.

**Core.AnalyticsPrevalence.Registry.value** _boolean_

Whether the item is prevalent.

**Core.AnalyticsPrevalence.Registry.data.global\_prevalence.value** _unknown_

The prevalence value.

**Core.AnalyticsPrevalence.Registry.data.global\_prevalence.description** _string_

A description of the prevalence metric.

**Core.AnalyticsPrevalence.Registry.data.local\_prevalence.value** _unknown_

The prevalence value.

**Core.AnalyticsPrevalence.Registry.data.local\_prevalence.description** _string_

A description of the prevalence metric.

**Core.AnalyticsPrevalence.Registry.data.prevalence.value** _unknown_

The prevalence value.

**Core.AnalyticsPrevalence.Registry.data.prevalence.description** _string_

A description of the prevalence metric.

</details>
