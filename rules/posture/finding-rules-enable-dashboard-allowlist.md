# Enable Dashboard Allowlist
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SUMOLOGIC_INSTANCE
FID: 160002086
FType: Dashboard Allowlist is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-dashboard-allowlist

## Description

If enabled, dashboards can be shared to users connecting from IP addresses or CIDRs in this allowlist without logging in. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'Administration' from the left panel. Click on 'Security' under 'Administration'. Navigate to the 'Service allowlist' settings tab. Enter the IP Address and CIDR under the 'IP Address or CIDR' text box. Click on 'Add' button. Select the suggested value for the 'Enable Dashboard Allowlist' checkbox.
