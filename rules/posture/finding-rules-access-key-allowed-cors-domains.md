# Access key allowed CORS Domains
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SUMOLOGIC_INSTANCE
FID: 160002104
FType: Access key allowed CORS Domains is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/access-key-allowed-cors-domains

## Description

You can restrict the API request only from certain domains by adding domain to allowlist. Sumo Logic will then only accept requests if the header matches a domain on the allowlist. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Click on 'Administration' option from the top panel. Navigate to 'Account Security Settings'. Click on the 'Access key' tab. Click On Add access key and check for setting 'Allowed CORS Domains'. Make changes as per suggested value.
