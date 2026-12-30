# Disable private repository forking for Github

ID: posture/finding-rules-disable-private-repository-forking-for-github
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Prohibit forking of private repositories in GitHub to protect sensitive code and data. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: In top right corner of GitHub, click your profile photo, then click Your organizations > Next to the organization, click Settings. Go to Access > Member privileges. Disable "Allow forking of private and internal repositories" option.
