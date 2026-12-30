# SMB signing not required on Domain Controller

ID: posture/detection-rules-smb-signing-not-required-on-domain-controller
Severity: Medium
Type: Detection
Tactics: TA0006 (TA0006) (TA0006)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies Domain Controllers where SMB signing is not enforced. Disabling SMB signing makes the server vulnerable to SMB relay attacks.

## Response

Enable SMB signing on the Domain Controller. Configure the 'Microsoft network server: Digitally sign communications (always)' Group Policy setting to 'Enabled'. Also enable 'Microsoft network client: Digitally sign communications (always)' on all domain members.
