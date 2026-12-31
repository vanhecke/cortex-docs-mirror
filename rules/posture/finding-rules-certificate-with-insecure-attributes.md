# Certificate with insecure attributes
Sev: Informational
Type: Finding
Cat: (uncategorized)
Module: ITDR
Assets: AD_CERTIFICATE
Clouds: ON_PREM
FID: 90000044
FType: Certificate with insecure attributes
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/certificate-with-insecure-attributes

## Description

Collects certificate attributes from Active Directory including encryption algorithm, key size, signature algorithm, and ownership information. Used as a data source for detection rules that identify certificates with weak or insecure configurations.
