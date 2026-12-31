# Password expiry requirements for Docusign
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000360
FType: Password expiry requirements for Docusign is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/password-expiry-requirements-for-docusign

## Description

Set password expiry policies for Docusign accounts to require users to change passwords periodically, reducing the risk of compromised credentials. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: In DocuSign dashboard - Go to Account > Security setting in the side panel. In Password Security, click on "Show Password Rules" button. In the pop-up window, set "Days until password expires" to 180 days.
