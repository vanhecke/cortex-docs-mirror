# Identity password age exceeds the configured threshold
Sev: Informational
Type: Finding
Cat: (uncategorized)
Module: ITDR
Assets: AD_MACHINE_ACCOUNT; AD_SERVICE_ACCOUNT; AD_USER
Clouds: ON_PREM
FID: 90000003
FType: Identity password age exceeds the configured threshold
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/identity-password-age-exceeds-the-configured-threshold

## Description

Identifies accounts whose password age exceeds the configured threshold. Stale passwords increase the likelihood of credential compromise through guessing, reuse, or previously exposed credentials.
