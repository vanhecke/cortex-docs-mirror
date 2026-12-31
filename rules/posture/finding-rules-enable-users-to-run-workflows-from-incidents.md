# Enable users to run workflows from incidents
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: DATADOG_TENANT
FID: 160000208
FType: Users to run workflows from incidents is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-users-to-run-workflows-from-incidents

## Description

Users can run a workflow directly from an incident. When disabled, the button to run a workflow is removed from the incident. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Go to Incidents > Settings. Go to General Incidents > Information. Toggle Workflows to enable or disable.
