# Remove dormant accounts from sensitive groups

ID: posture/finding-rules-remove-dormant-accounts-from-sensitive-groups
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Remove dormant or inactive accounts from sensitive groups to minimize the risk of unauthorized access or misuse of privileged permissions associated with those groups. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Review this security control list of exposed entities to discover which of your sensitive accounts are dormant. Take appropriate action on those entities by removing their privileged access rights or by deleting the account. To achieve a full score, you must remediate all exposed entities.
