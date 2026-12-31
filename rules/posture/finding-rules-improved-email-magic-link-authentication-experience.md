# Improved email magic link authentication experience
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: OKTA_INSTANCE
FID: 160000045
FType: Improved email magic link authentication experience is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/improved-email-magic-link-authentication-experience

## Description

Email magic links now allow end users to authenticate in two different contexts. They can authenticate in the same location where they click the magic link; or, if they click the link in a different browser, they can enter a one-time password to proceed. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions:
