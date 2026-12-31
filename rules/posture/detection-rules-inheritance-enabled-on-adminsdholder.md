# Inheritance enabled on AdminSDHolder
Sev: Critical
Type: Detection
Cat: IDENTITY
Module: ITDR
Assets: AD_CONTAINER
Clouds: ON_PREM
GenFinding: no
Tactic: TA0003 (TA0003); TA0004 (TA0004)
Tech: T1098 (T1098)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/inheritance-enabled-on-adminsdholder

## Description

Detects when inheritance is enabled on the AdminSDHolder ACL. AdminSDHolder controls the ACL template for all privileged accounts. Enabling inheritance is extremely rare and could indicate an attempt to backdoor privileged objects.

## Remediation

Disable inheritance on the AdminSDHolder object immediately. Use ADSI Edit or PowerShell to restore the default ACL with inheritance disabled: Set-Acl on CN=AdminSDHolder,CN=System,DC=... with SetAccessRuleProtection($true, $false).
