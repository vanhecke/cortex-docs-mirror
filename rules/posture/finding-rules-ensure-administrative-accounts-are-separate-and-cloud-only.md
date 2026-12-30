# Ensure Administrative accounts are separate and cloud-only

ID: posture/finding-rules-ensure-administrative-accounts-are-separate-and-cloud-only
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Admin accounts should be kept seperate from the typical userbase. This allows for tracking highly permissive user accounts. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Navigate to Microsoft 365 admin center Click to expand Users select Active users. Sort by the Licenses column. For each user account in an administrative role verify the following: The account is Cloud only (not synced) The account is assigned a license that is not associated with applications i.e. (Microsoft Entra ID P1, Microsoft Entra ID P2)
