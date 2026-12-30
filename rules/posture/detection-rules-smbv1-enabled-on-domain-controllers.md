# SMBv1 enabled on Domain Controllers

ID: posture/detection-rules-smbv1-enabled-on-domain-controllers
Severity: High
Type: Detection
Tactics: TA0006 (TA0006) (TA0006), TA0008 (TA0008) (TA0008)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies Domain Controllers where the legacy SMBv1 protocol is enabled. SMBv1 is highly vulnerable and should be disabled across the environment.

## Response

Disable SMBv1 on the Domain Controller. SMBv1 is a legacy protocol with known vulnerabilities such as EternalBlue. Use the PowerShell command 'Disable-WindowsOptionalFeature -Online -FeatureName SMB1Protocol' or configure it via Group Policy. Verify that no critical applications depend on SMBv1 before disabling, and ensure SMBv2/v3 is enabled as a replacement.
