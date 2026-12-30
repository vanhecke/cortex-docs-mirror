# Disable 'Members will be able to create public repositories, visible to anyone' for Github

ID: posture/finding-rules-disable-members-will-be-able-to-create-public-repositories-visible-to-anyone-for-github
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Prevent members from creating public repositories in GitHub to maintain control over visibility and access. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: In top right corner of GitHub, click your profile photo, then click Your organizations > Next to the organization, click Settings. Go to Access > Member privileges. Disable "Public" option in the "Repository creation" section.
