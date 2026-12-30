# Disable 'members with admin permissions for repositories can delete or transfer repositories' for Github

ID: posture/finding-rules-disable-members-with-admin-permissions-for-repositories-can-delete-or-transfer-repositories
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Restrict members with admin permissions from deleting or transferring repositories in GitHub to prevent accidental or unauthorized changes. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: In top right corner of GitHub, click your profile photo, then click Your organizations > Next to the organization, click Settings. Go to Access > Member privileges. Disable "Allow members to delete or transfer repositories for this organization" option in the "Admin repository permissions" section.
