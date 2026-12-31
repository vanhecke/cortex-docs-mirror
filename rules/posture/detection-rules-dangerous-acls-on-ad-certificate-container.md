# Dangerous ACLs on AD certificate container
Sev: Critical
Type: Detection
Cat: IDENTITY
Module: ITDR
Assets: AD_CONTAINER
Clouds: ON_PREM
GenFinding: no
Tactic: TA0006 (TA0006); TA0003 (TA0003)
Tech: T1649 (T1649)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/dangerous-acls-on-ad-certificate-container

## Description

Identifies non-default permissions on AD Certificate Services PKI containers (NTAuthCertificates, Public Key Services, Certification Authorities). Unauthorized access can be abused to manipulate the PKI trust chain.

## Remediation

Remove non-default permissions from the certificate container. Only Enterprise Admins and Cert Publishers should have permissions on PKI containers. Review ACEs using ADSI Edit on CN=Public Key Services,CN=Services,CN=Configuration.
