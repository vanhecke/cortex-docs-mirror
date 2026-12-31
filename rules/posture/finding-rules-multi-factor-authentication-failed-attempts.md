# Multi-factor Authentication Failed attempts
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: CISCO_DUO_INSTANCE
FID: 160000848
FType: Multi-factor Authentication Failed attempts is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/multi-factor-authentication-failed-attempts

## Description

Adjust the number of consecutive failed authentication attempts allowed before the user's account is locked out to prevent brute force attacks. The user lockout counter increments after each failed authentication attempt (such as push timeout or incorrect passcode entered). The default lockout threshold is ten failed attempts. Recommended Value: At most [ 10 ]

## Remediation

Remediation Instructions: Log in to the Cisco Admin Portal. Click on Settings. Click on Lockout and Fraud, then move to Multi-Factor Authentication. Go to Failed attempts. Set to Locked Out after 10 consecutive failed attempts.
