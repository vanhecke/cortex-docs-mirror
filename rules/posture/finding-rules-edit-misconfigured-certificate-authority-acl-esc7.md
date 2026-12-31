# Edit misconfigured Certificate Authority ACL (ESC7)
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000289
FType: Edit misconfigured Certificate Authority ACL (ESC7) is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/edit-misconfigured-certificate-authority-acl-esc7

## Description

Edit misconfigured Certificate Authority ACL (ESC7) to ensure that only authorized users and groups have the necessary permissions to manage or modify certificate authorities, preventing unauthorized changes or misuse. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Identify the misconfigured ACL entry (for example - “Manage CA” permission granted to the “authenticated users” built-in group) and remove any unnecessary permissions granting built-in groups “Mange CA” or/and “Manage certificates” permissions.
