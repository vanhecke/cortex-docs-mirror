# Enforce IP allow list configuration for org resources for Github

ID: posture/finding-rules-enforce-ip-allow-list-configuration-for-org-resources-for-github
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Implement an IP allow list for GitHub organization resources to control access based on approved IP addresses. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: In top right corner of GitHub, click your profile photo, then click Your organizations > Next to the organization, click Settings. Go to Security > Authentication security. Check "Enable IP allow list configuration for installed GitHub Apps" option.
