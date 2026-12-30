# Domain without LAPS installed

ID: posture/detection-rules-domain-without-laps-installed
Severity: High
Type: Detection
Tactics: TA0008 (TA0008) (TA0008), TA0006 (TA0006) (TA0006)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies domains that do not have LAPS (Local Administrator Password Solution) installed. Without LAPS, local admin passwords are often shared across machines, enabling lateral movement.

## Response

Deploy Microsoft LAPS in the domain. Install the LAPS schema extension, configure GPO settings, and deploy the LAPS client to all domain-joined computers. Windows LAPS is built into Windows Server 2019+ and Windows 10/11 with April 2023 updates.
