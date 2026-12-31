# Account with Constrained Delegation configured to krbtgt
Sev: Critical
Type: Detection
Cat: IDENTITY
Module: ITDR
Assets: AD_MACHINE_ACCOUNT; AD_SERVICE_ACCOUNT; AD_USER
Clouds: ON_PREM
GenFinding: no
Tactic: TA0006 (TA0006); TA0004 (TA0004)
Tech: T1558 (T1558)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/account-with-constrained-delegation-configured-to-krbtgt

## Description

Identifies accounts that have constrained delegation configured to the krbtgt service. Creating a Kerberos delegation to the krbtgt account allows that principal (user or computer) to generate a TGS request to the krbtgt account as any user, which has the effect of generating a TGT similar to a Golden Ticket.

## Remediation

Remove the krbtgt service from the account's msDS-AllowedToDelegateTo attribute immediately. In Active Directory Users and Computers, open the account properties, go to the Delegation tab, and remove any entries referencing the krbtgt service. There is no legitimate reason for an account to have constrained delegation to krbtgt. Investigate whether this configuration was set maliciously as it could indicate a persistence mechanism.
