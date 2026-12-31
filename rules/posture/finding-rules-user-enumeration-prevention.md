# User Enumeration Prevention
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: OKTA_INSTANCE
FID: 160000034
FType: User Enumeration Prevention is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/user-enumeration-prevention

## Description

When this feature is enabled, your org is protected against attackers who attempt to identify user accounts and authenticator enrollments. Every new device login will show the password and email if email authentication is allowed in the org. If the user does not exist or cannot log in, they will receive an authenticator verification error. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: In the Admin Console, go to Security > General. In the 'User Enumeration Prevention section', Click 'Edit'. Select the recommended value from the 'User Enumeration prevention' drop-down list. Click 'Save'.
