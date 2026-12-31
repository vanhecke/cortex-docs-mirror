# Certificate template with insecure attributes
Sev: Informational
Type: Finding
Cat: (uncategorized)
Module: ITDR
Assets: AD_CERTIFICATE_TEMPLATE
Clouds: ON_PREM
FID: 90000024
FType: Certificate template with insecure attributes
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/certificate-template-with-insecure-attributes

## Description

Captures Active Directory Certificate Services (AD CS) certificate template attribute configurations and computes ESC vulnerability flags. This finding identifies templates with insecure attributes such as CT_FLAG_ENROLLEE_SUPPLIES_SUBJECT (ESC1 prerequisite) or CT_FLAG_NO_SECURITY_EXTENSION (ESC9). It serves as the data source for detection rules that identify specific insecure attribute combinations.
