# Edit misconfigured certificate templates ACL (ESC4)
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000290
FType: Edit misconfigured certificate templates ACL (ESC4) is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/edit-misconfigured-certificate-templates-acl-esc4

## Description

Edit misconfigured certificate templates ACL (ESC4) to control which users or groups can enroll for certificates based on specific templates, preventing unauthorized certificate issuance or misuse. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Identify the vulnerable certificate template, and remove overly permissive modifications permissions (e.g. WriteProperty), which allows any user to change the settings of that certificate template.
