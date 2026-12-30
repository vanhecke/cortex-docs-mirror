# Ensure that password hash sync is enabled for hybrid deployments

ID: posture/finding-rules-ensure-that-password-hash-sync-is-enabled-for-hybrid-deployments
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Enable password hash sync for hybrid deployments to ensure consistent password management. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: To use password hash synchronization in your organization, you need to install Microsoft Entra ID Connect and configure directory synchronization between your on-premises Active Directory instance and your Microsoft Entra ID instance. The "Enable password hash synchronization" documentation explains password hash synchronization and how to enable it.
