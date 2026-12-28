---
tags:
  - cortex-xsiam
  - cortex-xdr
  - cortex-cloud
  - cortex-cloud-runtime
  - cortex-cloud-posture
  - cortex-agentix
---

# RCS commands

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

<details>

<summary>Arguments</summary>

| Argument Name             | Description                                                                        | Required |
| ------------------------- | ---------------------------------------------------------------------------------- | -------- |
| attack\_surface\_rule\_id | The attack surface rule ID (service type) from the attack surface service context. | Required |
| internal\_issue\_id       | The internal ID of the issue associated with the attack surface service.           | Required |
| service\_id               | The service ID from the attack surface service context.                            | Required |

</details>

<details>

<summary>Outputs</summary>

**Core.RCSScan.ScanID** _string_

The ID of the remediation confirmation scan.

</details>

### pollRCSScan

***

Checks the status of a remediation confirmation scan (RCS) by scan ID.

**Required licenses**

This command requires one of the following licenses:

* Cortex XSIAM Premium
* Cortex XSIAM Enterprise with Attack Surface Management add-on or Exposure Management add-on
* Cortex XDR with Attack Surface Management add-on or Exposure Management add-on

<details>

<summary>Arguments</summary>

| Argument Name | Description          | Required |
| ------------- | -------------------- | -------- |
| scan\_id      | The scan ID to poll. | Required |

</details>

<details>

<summary>Outputs</summary>

**Core.RCSPoll.ScanID** _string_

The scan ID that was polled.

**Core.RCSPoll.Status** _string_

The scan status (IN\_PROGRESS, FAILED\_TIMEOUT, FAILED\_ERROR, SUCCESS).

**Core.RCSPoll.Result** _string_

The scan result if status is SUCCESS (REMEDIATED, UNREMEDIATED).

</details>
