# Modify unsecure Kerberos delegations to prevent impersonation

ID: posture/finding-rules-modify-unsecure-kerberos-delegations-to-prevent-impersonation
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Modify unsecure Kerberos delegations to prevent impersonation, Enhances Kerberos security by preventing unauthorized access via delegation. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Review this security control list of exposed entities to discover which of your non-domain controller entities are configured for unsecure Kerberos delegation. Take appropriate action on those at-risk users, such as removing their unconstrained attribute or changing it to a more secure constrained delegation. To achieve a full score, you must remediate all exposed entities.
