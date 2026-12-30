# Disable 'Allow repository administrators to invite outside collaborators to repositories for this organization for Github

ID: posture/finding-rules-disable-allow-repository-administrators-to-invite-outside-collaborators-to-repositories-for
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Prevent repository administrators from inviting external collaborators to GitHub repositories to maintain internal control. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: In top right corner of GitHub, click your profile photo, then click Your organizations > Next to the organization, click Settings. Go to Access > Member privileges. Disable "Allow repository administrators to delete issues for this organization" option in the "Admin repository permissions" section.
