# Enabled built-in guest account
Sev: Medium
Type: Detection
Cat: IDENTITY
Module: ITDR
Assets: AD_USER
Clouds: ON_PREM
GenFinding: no
Tactic: TA0001 (TA0001)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/enabled-built-in-guest-account

## Description

Identifies if the built-in Guest account is enabled in the Active Directory. Enabling this account introduces security risks by allowing anonymous access to the domain, which threat actors might use to conduct reconnaissance and potentially compromise network integrity.

## Remediation

Disable the built-in Guest account in Active Directory. Open Active Directory Users and Computers, locate the Guest account, right-click and select 'Disable Account'. Verify that no services or applications depend on this account before disabling.
