# Enable high security plugin for ServiceNow
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000415
FType: High security plugin for ServiceNow is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-high-security-plugin-for-servicenow

## Description

Enable the high security plugin in ServiceNow to enhance overall platform security with advanced features. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Navigate to System Applications > All Available Applications > All. Find the 'com.glide.high_security' plugin using the filter criteria and search bar. Click Install, and then in the Activate Plugin dialog box, click Activate.
