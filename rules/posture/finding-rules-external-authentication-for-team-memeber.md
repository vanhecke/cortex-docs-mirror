# External Authentication for team memeber
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZENDESK_INSTANCE
FID: 160002271
FType: External Authentication for team memeber is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/external-authentication-for-team-memeber

## Description

Team members can sign in using third-party services. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log in to Zendesk Admin Center. Go to Account → Security → Team member authentication. Scroll to the 'External authentication' section. Enable the 'External authentication' checkbox. Configure your SAML or OpenID Connect provider settings. Click Save.
