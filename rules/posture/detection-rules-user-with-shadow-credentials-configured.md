# User with shadow credentials configured
Sev: Medium
Type: Detection
Cat: IDENTITY
Module: ITDR
Assets: AD_SERVICE_ACCOUNT; AD_USER
Clouds: ON_PREM
GenFinding: no
Tactic: TA0003 (TA0003); TA0006 (TA0006)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/user-with-shadow-credentials-configured

## Description

Identifies user and service accounts with the msDS-KeyCredentialLink attribute set. Shadow credentials allow authentication without the account password, potentially indicating a persistence mechanism set by an attacker using tools like Whisker or pyWhisker.

## Remediation

Verify whether Windows Hello for Business (WHfB) is enabled for this account. If WHfB is not in use, remove the msDS-KeyCredentialLink attribute as it may indicate unauthorized shadow credentials. Investigate how the attribute was set and check for signs of compromise.
