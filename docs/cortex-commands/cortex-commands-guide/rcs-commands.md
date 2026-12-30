# RCS commands

Path: Cortex Commands Guide > RCS commands
Source: https://cortex-docs.paloaltonetworks.com/cortex-commands-guide/cortex-commands-guide/rcs-commands
Products: cortex-xsiam, cortex-xdr, cortex-cloud, cortex-cloud-runtime, cortex-cloud-posture, cortex-agentix
* [createRCSScan](#creatercsscan)
* [pollRCSScan](#pollrcsscan)

### createRCSScan

***

Creates or gets a remediation confirmation scanning (RCS) request. Returns an existing scan if one matches the filters, or creates a new one.

**Required licenses**

This command requires one of the following licenses:

* Cortex XSIAM Premium
* Cortex XSIAM Enterprise with Attack Surface Management add-on or Exposure Management add-on
* Cortex XDR with Attack Surface Management add-on or Exposure Management add-on

**Arguments**

| Argument Name | Description | Required |
| --- | --- | --- |
| attack_surface_rule_id | The attack surface rule ID (service type) from the attack surface service context. | Required |
| internal_issue_id | The internal ID of the issue associated with the attack surface service. | Required |
| service_id | The service ID from the attack surface service context. | Required |

**Outputs**

**Core.RCSScan.ScanID** _string_

The ID of the remediation confirmation scan.

### pollRCSScan

***

Checks the status of a remediation confirmation scan (RCS) by scan ID.

**Required licenses**

This command requires one of the following licenses:

* Cortex XSIAM Premium
* Cortex XSIAM Enterprise with Attack Surface Management add-on or Exposure Management add-on
* Cortex XDR with Attack Surface Management add-on or Exposure Management add-on

**Arguments**

| Argument Name | Description | Required |
| --- | --- | --- |
| scan_id | The scan ID to poll. | Required |

**Outputs**

**Core.RCSPoll.ScanID** _string_

The scan ID that was polled.

**Core.RCSPoll.Status** _string_

The scan status (IN_PROGRESS, FAILED_TIMEOUT, FAILED_ERROR, SUCCESS).

**Core.RCSPoll.Result** _string_

The scan result if status is SUCCESS (REMEDIATED, UNREMEDIATED).
