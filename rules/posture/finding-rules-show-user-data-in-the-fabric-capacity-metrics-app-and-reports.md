# Show user data in the Fabric Capacity Metrics app and reports
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: POWER_BI_TENANT
FID: 160003109
FType: Show user data in the Fabric Capacity Metrics app and reports is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/show-user-data-in-the-fabric-capacity-metrics-app-and-reports

## Description

With this setting on, active user data, including names and email addresses, are displayed in the Capacity Metrics app and reports. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Visit Power BI using this url - https://app.powerbi.com/ Navigate to settings page from right panel. Click on Admin portal Choose the Tenant settings tab. Click on the 'Show user data in the Fabric Capacity Metrics app and reports' under Audit and usage settings Choose the Checkbox according to the suggested recommended value.
