# Service account is a Domain Admin
Sev: Medium
Type: Detection
Cat: IDENTITY
Module: ITDR
Assets: AD_SERVICE_ACCOUNT
Clouds: ON_PREM
GenFinding: no
Tactic: TA0006 (TA0006); TA0004 (TA0004)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/service-account-is-a-domain-admin

## Description

Identifies service accounts that are members of the Domain Admins group. Service accounts with excessive privileges increase risk if compromised, as they provide a high-privilege attack path.

## Remediation

Remove the service account from the Domain Admins group. Create a dedicated security group with only the minimum permissions required for the service to function. Migrate the service to use a Group Managed Service Account (gMSA) with least-privilege access.
