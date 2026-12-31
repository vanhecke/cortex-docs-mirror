# SSO Trusted IP
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SPLUNK_INSTANCE
FID: 160002072
FType: SSO Trusted IP is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/sso-trusted-ip

## Description

This setting is used to set IP addresses to be accepted as trusted logins from, Comma-separated list to use for more than one IP address number. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Navigate to 'Settings' on the top right of the dashboard. Click on the 'Server Settings' under the 'System' section. Click on 'General Settings'. Enter the suggested IP Addresses for trusted logins under 'SSO Trusted IP'. Navigate to the bottom of the page and click on the 'Save' button.
