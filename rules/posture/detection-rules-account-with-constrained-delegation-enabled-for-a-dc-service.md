# Account with constrained delegation enabled for a DC service
Sev: High
Type: Detection
Cat: IDENTITY
Module: ITDR
Assets: AD_MACHINE_ACCOUNT; AD_SERVICE_ACCOUNT; AD_USER
Clouds: ON_PREM
GenFinding: no
Tactic: TA0006 (TA0006); TA0004 (TA0004)
Tech: T1187 (T1187)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/account-with-constrained-delegation-enabled-for-a-dc-service

## Description

Identifies accounts that have constrained delegation configured to services running on Domain Controllers. Constrained delegation to DC services allows the account to authenticate to those services as any user not protected against delegation, which can lead to privilege escalation and full domain compromise.

## Remediation

Remove the DC service SPNs from the account's msDS-AllowedToDelegateTo attribute. In Active Directory Users and Computers, open the account properties, go to the Delegation tab, and remove any entries referencing Domain Controller services. Constrained delegation to DC services should not be allowed as it can be exploited for privilege escalation and full domain compromise.
