# Disable 'Allow members to view dependency insights' for Github

ID: posture/finding-rules-disable-allow-members-to-view-dependency-insights-for-github
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Prevent members from viewing dependency insights in GitHub to restrict access to sensitive information. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: In top right corner of GitHub, click your profile photo, then click Your organizations > Next to the organization, click Settings. Go to Access > Member privileges. Disable "Allow members to view dependency insights" option in the "Member organization permissions" section.
