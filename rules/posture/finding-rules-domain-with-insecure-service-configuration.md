# Domain with insecure service configuration
Sev: Informational
Type: Finding
Cat: (uncategorized)
Module: ITDR
Assets: AD_DOMAIN
Clouds: ON_PREM
FID: 90000034
FType: Domain with insecure service configuration
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/domain-with-insecure-service-configuration

## Description

Identifies Active Directory domains that have insecure configurations, such as allowing anonymous access, outdated functional levels, allowing unprivileged users to create computer or service accounts, or missing LAPS deployment.
