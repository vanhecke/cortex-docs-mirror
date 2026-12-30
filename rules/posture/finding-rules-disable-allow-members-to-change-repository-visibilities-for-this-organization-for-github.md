# Disable 'Allow members to change repository visibilities for this organization' for Github

ID: posture/finding-rules-disable-allow-members-to-change-repository-visibilities-for-this-organization-for-github
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Prevent members from changing repository visibility in GitHub to ensure consistent access control. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: In top right corner of GitHub, click your profile photo, then click Your organizations > Next to the organization, click Settings. Go to Access > Member privileges. Disable "Allow members to change repository visibilities for this organization" option in the "Admin repository permissions" section.
