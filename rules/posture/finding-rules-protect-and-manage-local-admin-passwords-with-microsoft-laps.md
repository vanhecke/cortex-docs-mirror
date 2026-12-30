# Protect and manage local admin passwords with Microsoft LAPS

ID: posture/finding-rules-protect-and-manage-local-admin-passwords-with-microsoft-laps
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Protect and manage local admin passwords with Microsoft LAPS, Secures local admin passwords by managing them with Microsoft's Local Administrator Password Solution (LAPS). Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Review this security control list of domains and devices not configured for Microsoft LAPS. Deploy Microsoft LAPS to actively manage the local administrator password of your devices. This is done through Active Directory along with Group Policy client-side extensions that will be installed on each Windows operating system. To achieve a full score, you must remediate all exposed entities.
