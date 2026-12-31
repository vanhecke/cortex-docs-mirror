# Human Credentials Were Not Rotated
Sev: Low
Type: Detection
Cat: IDENTITY
Module: SAAS_IDENTITY
Assets: AUTH0_USER; ENTRAID_USER; JAMF_PRO_USER; JUMPCLOUD_USER; LASTPASS_USER; MULESOFT_USER; ONELOGIN_USER; QUALTRICS_USER
FID: 200000002
GenFinding: yes
Tactic: TA0006 (TA0006)
Tech: T1552 (T1552)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/human-credentials-were-not-rotated

## Description

Detects users whose password has not been rotated for more than 90 days. Stale credentials increase the risk of credential-based attacks.

## Remediation

Manual steps: Auth0 User, Jamf Pro User, JumpCloud User +5 more - Rotate the password of the user in the management console of the SaaS provider that owns it: Sign in to the management console of the identity provider that owns {entity}. Reset the password of {entity}, or require the user to change it at the next sign-in. Set a password policy that requires a password change at least every 90 days, or move the user to passwordless or single sign-on (SSO) authentication.
