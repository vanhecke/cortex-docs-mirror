# Ensure that only organizationally managed/approved public groups exist

ID: posture/finding-rules-ensure-that-only-organizationally-managed-approved-public-groups-exist
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Ensure that all existing public groups are officially managed and approved by your organization to maintain control over group memberships, access, and content sharing, reducing the risk of unauthorized information disclosure or misuse. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: In the Microsoft 365 Administration portal, go to: Teams & groups -> Active teams & groups. For each group, under Settings, make sure Privacy is set to 'Private'.
