# Computer object with Server Trust Account flag (rogue DC)
Sev: Critical
Type: Detection
Cat: IDENTITY
Module: ITDR
Assets: AD_MACHINE_ACCOUNT
Clouds: ON_PREM
GenFinding: no
Tactic: TA0003 (TA0003); TA0006 (TA0006)
Tech: T1098 (T1098)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/computer-object-with-server-trust-account-flag-rogue-dc

## Description

Detects computer objects with the SERVER_TRUST_ACCOUNT (0x2000) UAC flag and Domain Controllers primary group (516) that lack TRUSTED_FOR_DELEGATION, indicating a rogue DC.

## Remediation

Immediately investigate the computer object. Remove the SERVER_TRUST_ACCOUNT flag from userAccountControl and reset the primary group ID to 515 (Domain Computers). Check for signs of compromise including unauthorized DCSync activity. Review who has DS-Install-Replica permissions on the domain.
