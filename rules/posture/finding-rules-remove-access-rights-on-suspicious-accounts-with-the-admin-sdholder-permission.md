# Remove access rights on suspicious accounts with the Admin SDHolder permission

ID: posture/finding-rules-remove-access-rights-on-suspicious-accounts-with-the-admin-sdholder-permission
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Remove access rights on suspicious accounts with the Admin SDHolder permission to prevent potential privilege escalation and unauthorized access to sensitive resources. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Review the list of exposed entities to discover which of your non-sensitive accounts have the Admin SDHolder permission. Take appropriate action on those entities by removing their privileged access rights. To achieve the full score, remediate all exposed entities.
