# Non-privileged account with adminCount attribute set
Sev: Low
Type: Detection
Cat: IDENTITY
Module: ITDR
Assets: AD_SERVICE_ACCOUNT; AD_USER
Clouds: ON_PREM
GenFinding: no
Tactic: TA0003 (TA0003)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/non-privileged-account-with-admincount-attribute-set

## Description

Identifies accounts that have the adminCount attribute set to 1 but are not currently members of any privileged Active Directory group. This typically indicates the account was previously in a privileged group and the adminCount attribute was not cleared after removal. Orphaned adminCount attributes prevent security descriptor inheritance and may indicate improper privilege lifecycle management.

## Remediation

Clear the adminCount attribute on the account by setting it to 0 or removing it. Then reset the security descriptor inheritance on the account by enabling 'Include inheritable permissions from this object's parent' in the account's Advanced Security Settings. Verify the account was intentionally removed from the privileged group.
