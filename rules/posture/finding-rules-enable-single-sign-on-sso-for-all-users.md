# Enable Single Sign On (SSO) for All Users
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: BOX_ORGANIZATION
FID: 160003061
FType: SSO is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-single-sign-on-sso-for-all-users

## Description

This setting allows enforcement of SSO so that all organization members must authenticate via an identity provider (IdP). Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'Admin Console' at the bottom left corner. Click on 'Enterprise Settings' in the left menu. Click on 'User Settings' under the navigation tab. Navigate to the 'Configure Single Sign On (SSO) for All Users' section. Enable the Toggle button for 'SSO test mode'. Select the suggested value for 'SSO required'. Click on 'save'.
