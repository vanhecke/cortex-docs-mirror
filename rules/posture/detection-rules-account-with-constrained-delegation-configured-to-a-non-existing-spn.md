# Account with constrained delegation configured to a non-existing SPN
Sev: Medium
Type: Detection
Cat: IDENTITY
Module: ITDR
Assets: AD_MACHINE_ACCOUNT; AD_SERVICE_ACCOUNT; AD_USER
Clouds: ON_PREM
GenFinding: no
Tactic: TA0006 (TA0006); TA0004 (TA0004)
Tech: T1098 (T1098)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/account-with-constrained-delegation-configured-to-a-non-existing-spn

## Description

Identifies accounts that have constrained delegation configured to SPNs whose target hosts no longer exist in the environment (ghost SPNs). When computers are decommissioned, their delegation configuration is not always cleaned up. Such a delegation could allow an attacker with privileges to write to the ServicePrincipalName attribute of another service account to escalate privileges on those services.

## Remediation

Remove the ghost SPNs from the account's msDS-AllowedToDelegateTo attribute. In Active Directory Users and Computers, open the account properties, go to the Delegation tab, and remove any entries referencing services on decommissioned computers. Regularly audit delegation configurations when decommissioning computers to prevent ghost SPN accumulation.
