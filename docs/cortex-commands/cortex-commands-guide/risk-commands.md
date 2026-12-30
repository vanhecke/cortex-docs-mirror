# Risk commands

Path: Cortex Commands Guide > Risk commands
Source: https://cortex-docs.paloaltonetworks.com/cortex-commands-guide/cortex-commands-guide/risk-commands
Products: cortex-xsiam, cortex-xdr, cortex-cloud, cortex-cloud-runtime, cortex-cloud-posture, cortex-agentix
* [getRiskyHosts](#getriskyhosts)
* [getRiskyUsers](#getriskyusers)

### getRiskyHosts

***

Retrieves the risk score of a specific host, or the hosts with the highest risk scores in the environment.

**Required licenses**

This command requires one of the following licenses:

* Cortex XSIAM Premium
* Cortex XDR (all licenses)
* Cloud Runtime Security
* Cloud Posture Security
* Exposure Management

**Arguments**

| Argument Name | Description | Required |
| --- | --- | --- |
| host_id | The host name of a specific host. | Optional |
| limit | Limit the number of hosts that will appear in the list. (Use limit when no specific host is requested). Default is 10. | Optional |

**Outputs**

**Core.RiskyHost.type** _string_

Form of identification element.

**Core.RiskyHost.id** _string_

Identification value of the type field.

**Core.RiskyHost.score** _number_

The score assigned to the host.

**Core.RiskyHost.risk_level** _string_

The risk level of the host.

**Core.RiskyHost.norm_risk_score** _number_

The normalized risk score of the host.

**Core.RiskyHost.reasons.date created** _string_

Date when the incident was created.

**Core.RiskyHost.reasons.description** _string_

Description of the incident.

**Core.RiskyHost.reasons.severity** _string_

The severity of the incident.

**Core.RiskyHost.reasons.status** _string_

The incident status.

**Core.RiskyHost.reasons.points** _number_

The score.

### getRiskyUsers

***

Retrieves the risk score of a specific user, or the users with the highest risk scores in the environment.

**Required licenses**

This command requires one of the following licenses:

* Cortex XSIAM Premium
* Cortex XDR (all licenses)
* Cloud Runtime Security
* Cloud Posture Security
* Exposure Management

**Arguments**

| Argument Name | Description | Required |
| --- | --- | --- |
| user_id | Unique ID of a specific user. User ID could be either of the `foo/dummy` format, or just `dummy`. | Optional |
| limit | Limit the number of users that will appear in the list. (limit should be used when no specific host is requested). Default is 10. | Optional |

**Outputs**

**Core.RiskyUser.type** _string_

Form of identification element.

**Core.RiskyUser.id** _string_

Identification value of the type field.

**Core.RiskyUser.score** _number_

The score assigned to the user.

**Core.RiskyUser.norm_risk_score** _number_

The normalized risk score of the user.

**Core.RiskyUser.reasons.date created** _string_

Date when the incident was created.

**Core.RiskyUser.reasons.description** _string_

Description of the incident.

**Core.RiskyUser.reasons.severity** _string_

The severity of the incident.

**Core.RiskyUser.reasons.status** _string_

The incident status.

**Core.RiskyUser.reasons.points** _number_

The score.

**Core.RiskyUser.risk_level** _string_

The risk level of the user.

**Core.RiskyUser.email** _string_

The email address of the user.
