# Add Responder Type
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: DATADOG_TENANT
FID: 160000209
FType: Add Responder Type is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/add-responder-type

## Description

Incident responder types can be assigned to users to make clear who's responsible for what during an incident. You can add new or editing existing types to your organization's needs. Recommended Value: Should not be equal to [ ]

## Remediation

Remediation Instructions: Navigate to Incident Settings > Responder Types. Click + Add Responder Type, below the table. Give your new responder type a name. Choose if the responder type is a One person role or a Multi person role. A One person role can be held by a single person per incident, while a Multi person role can be held by an unlimited number of people per incident. Give the responder type a description. This description appears in the UI for selecting a role to assign to your teammates. Click Save.
