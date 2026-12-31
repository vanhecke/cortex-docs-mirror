# Service Allowlist
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SUMOLOGIC_INSTANCE
FID: 160002096
FType: Service Allowlist is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/service-allowlist

## Description

Service Allowlist setting allows users to explicitly grant access to specific IP addresses and/or CIDR notations for logins, APIs, and dashboard access. Recommended Value: At least [ 1 ]

## Remediation

Remediation Instructions: Log into the application. Navigate to the 'Administration' option from the left panel. Navigate to on 'Account Security Settings'. Click on 'Service Allowlist Settings' tab. Select the suggested value for the 'Enable Login / API Allowlist' checkbox. Select the suggested value for the 'Enable Dashboard Allowlist' checkbox. Enter the suggested IP Address and CIDR under the 'IP Address or CIDR' text box. Provide a description under the 'Description' text box. Click on 'Add' button.
