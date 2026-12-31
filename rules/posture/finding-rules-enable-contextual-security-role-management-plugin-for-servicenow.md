# Enable Contextual Security: Role Management plugin for ServiceNow
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000418
FType: Role Management plugin for ServiceNow is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-contextual-security-role-management-plugin-for-servicenow

## Description

Activate the Contextual Security: Role Management plugin in ServiceNow to manage roles and permissions securely. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Navigate to System Applications > All Available Applications > All. Find the 'com.glide.role_management' plugin using the filter criteria and search bar. Click Install, and then in the Activate Plugin dialog box, click Activate.
