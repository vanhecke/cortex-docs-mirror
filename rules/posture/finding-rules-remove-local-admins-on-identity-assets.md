# Remove local admins on identity assets

ID: posture/finding-rules-remove-local-admins-on-identity-assets
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Remove local administrator privileges from identity assets, such as servers or workstations, to reduce the risk of lateral movement or privilege escalation in case of a compromise. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Review this list of exposed entities to discover which of your accounts have local admin rights on your identity assets. Take appropriate action on those entities by removing their privileged access rights. To achieve the full score, remediate all exposed entities.
