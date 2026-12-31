# User with privileged SID history
Sev: Medium
Type: Detection
Cat: IDENTITY
Module: ITDR
Assets: AD_SERVICE_ACCOUNT; AD_USER
Clouds: ON_PREM
GenFinding: no
Tactic: TA0004 (TA0004)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/user-with-privileged-sid-history

## Description

Identifies user accounts that have privileged SIDs in their sIDHistory attribute. Attackers may inject privileged SIDs into this attribute to grant an account elevated rights without adding it to privileged groups.

## Remediation

Remove the privileged SIDs from the sIDHistory attribute of the user account. Use PowerShell to clear the sIDHistory: Set-ADUser -Identity -Remove @{sIDHistory=}. Investigate how the privileged SIDs were added, as this may indicate a compromise or unauthorized change.
