# Organization members can create public repositories

ID: appsec/appsec_cicd_44
Severity: Low
Tags: cortex-cloud, appsec

Organization members are allowed to create public repositories. This can lead to internal code being inadvertently exposed publicly, being accessible to external users.

## Response

Restrict organization members from creating public repositories. To apply the restriction, follow the instructions on the GitHub documentation: https://docs.github.com/en/organizations/managing-organization-settings/restricting-repository-creation-in-your-organization
