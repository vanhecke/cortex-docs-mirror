# Organization level: Require two-factor authentication when signing in
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MIRO_ORGANIZATION
FID: 160001273
FType: Require two-factor authentication when signing in is not required
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/organization-level-require-two-factor-authentication-when-signing-in

## Description

2FA adds an extra layer of security to online profiles, going beyond just username and password. Enterprise Company Admins can mandate an additional proof of identity when users access their organization's Miro subscription. This requirement is applicable for all logins using email and password. For companies utilizing SSO, 2FA specifically includes external collaborators; for organizations without SSO, it extends to all users. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'profile icon' from the top right corner. Click on the 'Admin Console' menu. In the Admin panel, click on 'Security' from the left-hand menu. Navigate to the 'Authentication' section under Security settings. Scroll down to the 'Two-factor authentication (2FA)' section. Toggle the 'Require two-factor authentication when signing in' option as per the suggested value.
