# Allowed IPs
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: INTERCOM_ACCOUNT
FID: 160003029
FType: Allowed IPs is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/allowed-ips-intercom-account-9dcd09ca-54b2-4b4b-a39f-b3e7e9d670e7

## Description

Enter a comma separated list of IPs and/or IP ranges. Recommended Value: At least [ 1 ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'Settings' at the bottom left corner. Click on the 'Workspace' dropdown from the extended left panel. Click on 'Security'. Navigate to 'workspace' tab. Navigate to the 'Workspace access restrictions' section. Toggle on 'Enable IP allowlist'. Change 'Allowed IP's' as per the suggested value. Note: This allows entry only when 'Enable IP allowlist' is set to true.
