# User with SID history to a non-existing domain
Sev: High
Type: Detection
Cat: IDENTITY
Module: ITDR
Assets: AD_SERVICE_ACCOUNT; AD_USER
Clouds: ON_PREM
GenFinding: no
Tactic: TA0004 (TA0004)
Tech: T1098 (T1098)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/user-with-sid-history-to-a-non-existing-domain

## Description

Identifies users with SID history entries pointing to non-existing or decommissioned domains. These can be abused for unauthorized access to resources that trust the old domain.

## Remediation

Review and remove SID history entries that point to non-existing domains. Use PowerShell to clear the sIDHistory attribute: Set-ADUser -Identity -Remove @{sIDHistory=}
