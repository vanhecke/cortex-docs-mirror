# Analytics commands

Path: Cortex Commands Guide > Analytics commands
Source: https://cortex-docs.paloaltonetworks.com/cortex-commands-guide/cortex-commands-guide/analytics-commands
Products: cortex-xsiam, cortex-xdr, cortex-cloud, cortex-cloud-runtime, cortex-cloud-posture, cortex-agentix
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

**Arguments**

| Argument Name | Description | Required |
| --- | --- | --- |
| process_command_line | A comma-separated list of process command lines. | Required |

**Outputs**

**Core.AnalyticsPrevalence.Cmd.process_command_line** _string_

The process command line.

**Core.AnalyticsPrevalence.Cmd.value** _boolean_

Whether the item is prevalent.

**Core.AnalyticsPrevalence.Cmd.data.global_prevalence.value** _unknown_

The prevalence value.

**Core.AnalyticsPrevalence.Cmd.data.global_prevalence.description** _string_

A description of the prevalence metric.

**Core.AnalyticsPrevalence.Cmd.data.local_prevalence.value** _unknown_

The prevalence value.

**Core.AnalyticsPrevalence.Cmd.data.local_prevalence.description** _string_

A description of the prevalence metric.

**Core.AnalyticsPrevalence.Cmd.data.prevalence.value** _unknown_

The prevalence value.

**Core.AnalyticsPrevalence.Cmd.data.prevalence.description** _string_

A description of the prevalence metric.

### getDomainAnalyticsPrevalence

***

Gets the prevalence of one or more domains.

**Required licenses**

This command is available with any Cortex XSIAM, Cortex XDR, and Cortex Cloud licenses.

**Arguments**

| Argument Name | Description | Required |
| --- | --- | --- |
| domain_name | A comma-separated list of domain names. | Required |

**Outputs**

**Core.AnalyticsPrevalence.Domain.domain_name** _string_

The domain name.

**Core.AnalyticsPrevalence.Domain.value** _boolean_

Whether the item is prevalent.

**Core.AnalyticsPrevalence.Domain.data.global_prevalence.value** _unknown_

The prevalence value.

**Core.AnalyticsPrevalence.Domain.data.global_prevalence.description** _string_

A description of the prevalence metric.

**Core.AnalyticsPrevalence.Domain.data.local_prevalence.value** _unknown_

The prevalence value.

**Core.AnalyticsPrevalence.Domain.data.local_prevalence.description** _string_

A description of the prevalence metric.

**Core.AnalyticsPrevalence.Domain.data.prevalence.value** _unknown_

The prevalence value.

**Core.AnalyticsPrevalence.Domain.data.prevalence.description** _string_

A description of the prevalence metric.

### getHashAnalyticsPrevalence

***

Gets the prevalence of one or more files, identified by their SHA256 hashes.

**Required licenses**

This command is available with any Cortex XSIAM, Cortex XDR, and Cortex Cloud licenses.

**Arguments**

| Argument Name | Description | Required |
| --- | --- | --- |
| sha256 | A comma-separated list of SHA256 hashes. | Required |

**Outputs**

**Core.AnalyticsPrevalence.Hash.sha256** _string_

The SHA256 hash.

**Core.AnalyticsPrevalence.Hash.value** _boolean_

Whether the item is prevalent.

**Core.AnalyticsPrevalence.Hash.data.global_prevalence.value** _unknown_

The prevalence value.

**Core.AnalyticsPrevalence.Hash.data.global_prevalence.description** _string_

A description of the prevalence metric.

**Core.AnalyticsPrevalence.Hash.data.local_prevalence.value** _unknown_

The prevalence value.

**Core.AnalyticsPrevalence.Hash.data.local_prevalence.description** _string_

A description of the prevalence metric.

**Core.AnalyticsPrevalence.Hash.data.prevalence.value** _unknown_

The prevalence value.

**Core.AnalyticsPrevalence.Hash.data.prevalence.description** _string_

A description of the prevalence metric.

### getIPAnalyticsPrevalence

***

Gets the prevalence of one or more IP addresses.

**Required licenses**

This command is available with any Cortex XSIAM, Cortex XDR, and Cortex Cloud licenses.

**Arguments**

| Argument Name | Description | Required |
| --- | --- | --- |
| ip_address | A comma-separated list of IP addresses. | Required |

**Outputs**

**Core.AnalyticsPrevalence.Ip.ip_address** _string_

The IP address.

**Core.AnalyticsPrevalence.Ip.value** _boolean_

Whether the item is prevalent.

**Core.AnalyticsPrevalence.Ip.data.global_prevalence.value** _unknown_

The prevalence value.

**Core.AnalyticsPrevalence.Ip.data.global_prevalence.description** _string_

A description of the prevalence metric.

**Core.AnalyticsPrevalence.Ip.data.local_prevalence.value** _unknown_

The prevalence value.

**Core.AnalyticsPrevalence.Ip.data.local_prevalence.description** _string_

A description of the prevalence metric.

**Core.AnalyticsPrevalence.Ip.data.prevalence.value** _unknown_

The prevalence value.

**Core.AnalyticsPrevalence.Ip.data.prevalence.description** _string_

A description of the prevalence metric.

### getProcessAnalyticsPrevalence

***

Gets the prevalence of one or more processes, identified by their process names.

**Required licenses**

This command is available with any Cortex XSIAM, Cortex XDR, and Cortex Cloud licenses.

**Arguments**

| Argument Name | Description | Required |
| --- | --- | --- |
| process_name | A comma-separated list of process names. | Required |

**Outputs**

**Core.AnalyticsPrevalence.Process.process_name** _string_

The process name.

**Core.AnalyticsPrevalence.Process.value** _boolean_

Whether the item is prevalent.

**Core.AnalyticsPrevalence.Process.data.global_prevalence.value** _unknown_

The prevalence value.

**Core.AnalyticsPrevalence.Process.data.global_prevalence.description** _string_

A description of the prevalence metric.

**Core.AnalyticsPrevalence.Process.data.local_prevalence.value** _unknown_

The prevalence value.

**Core.AnalyticsPrevalence.Process.data.local_prevalence.description** _string_

A description of the prevalence metric.

**Core.AnalyticsPrevalence.Process.data.prevalence.value** _unknown_

The prevalence value.

**Core.AnalyticsPrevalence.Process.data.prevalence.description** _string_

A description of the prevalence metric.

### getRegistryAnalyticsPrevalence

***

Gets the prevalence of one or more registry paths, identified by paired key and value names.

**Required licenses**

This command is available with any Cortex XSIAM, Cortex XDR, and Cortex Cloud licenses.

**Arguments**

| Argument Name | Description | Required |
| --- | --- | --- |
| key_name | A comma-separated list of registry key names. Must be the same length as value_name. | Required |
| value_name | A comma-separated list of registry value names. Must be the same length as key_name. | Required |

**Outputs**

**Core.AnalyticsPrevalence.Registry.key_name** _string_

The registry key name.

**Core.AnalyticsPrevalence.Registry.value_name** _string_

The registry value name.

**Core.AnalyticsPrevalence.Registry.value** _boolean_

Whether the item is prevalent.

**Core.AnalyticsPrevalence.Registry.data.global_prevalence.value** _unknown_

The prevalence value.

**Core.AnalyticsPrevalence.Registry.data.global_prevalence.description** _string_

A description of the prevalence metric.

**Core.AnalyticsPrevalence.Registry.data.local_prevalence.value** _unknown_

The prevalence value.

**Core.AnalyticsPrevalence.Registry.data.local_prevalence.description** _string_

A description of the prevalence metric.

**Core.AnalyticsPrevalence.Registry.data.prevalence.value** _unknown_

The prevalence value.

**Core.AnalyticsPrevalence.Registry.data.prevalence.description** _string_

A description of the prevalence metric.
