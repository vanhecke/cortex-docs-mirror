# Enable users to delete incidents
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: DATADOG_TENANT
FID: 160000207
FType: Users to delete incidents is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-users-to-delete-incidents

## Description

Deleted incidents become inaccessible to all users and are removed from analytics. Deleting an incident cannot be undone. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Go to Incidents > Settings. Go to General Incidents > Information. Toggle Incident Deletion to enable or disable.
