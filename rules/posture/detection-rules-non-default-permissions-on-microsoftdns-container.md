# Non-default permissions on MicrosoftDNS container
Sev: High
Type: Detection
Cat: IDENTITY
Module: ITDR
Assets: AD_CONTAINER
Clouds: ON_PREM
GenFinding: no
Tactic: TA0006 (TA0006); TA0008 (TA0008)
Tech: T1098 (T1098)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/non-default-permissions-on-microsoftdns-container

## Description

Identifies non-default permissions on the MicrosoftDNS container, which stores all DNS zones and records. Unauthorized access can be abused to modify DNS records for interception or takeover attacks.

## Remediation

Remove non-default permissions from the MicrosoftDNS container. Only DnsAdmins, Domain Admins, and Enterprise Admins should have permissions on this container. Review ACEs using ADSI Edit and remove unauthorized entries.
