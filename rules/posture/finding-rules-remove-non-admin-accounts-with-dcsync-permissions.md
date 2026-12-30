# Remove non-admin accounts with DCSync permissions

ID: posture/finding-rules-remove-non-admin-accounts-with-dcsync-permissions
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Remove non-admin accounts with DCSync permissions, Improves security by removing DCSync permissions from non-admin accounts. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Review this list of exposed entities to discover which of your accounts have DCSync permissions and are also non-domain admins. Take appropriate action on those entities by removing their privileged access rights. To achieve the full score, remediate all exposed entities.
