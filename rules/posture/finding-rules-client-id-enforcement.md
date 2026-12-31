# Client ID Enforcement
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MULESOFT_ORGANIZATION
FID: 160002742
FType: Client ID Enforcement is not required
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/client-id-enforcement

## Description

[shared B0260]

## Remediation

Remediation Instructions: Sign in to Anypoint Platform using an account that has the Organization Administrator permission. In the navigation bar or the main Anypoint Platform page, click API Manager. In API Manager, select Automated Policies from the left navigation menu. Click Apply new automated policy. Select the Client ID Enforcement policy that you want to configure as a provided policy. You can configure any included policies as an automated policy. Click Apply.
