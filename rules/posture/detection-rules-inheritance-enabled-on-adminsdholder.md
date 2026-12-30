# Inheritance enabled on AdminSDHolder

ID: posture/detection-rules-inheritance-enabled-on-adminsdholder
Severity: Critical
Type: Detection
MITRE: T1098 (T1098) (T1098)
Tactics: TA0003 (TA0003) (TA0003), TA0004 (TA0004) (TA0004)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Detects when inheritance is enabled on the AdminSDHolder ACL. AdminSDHolder controls the ACL template for all privileged accounts. Enabling inheritance is extremely rare and could indicate an attempt to backdoor privileged objects.

## Response

Disable inheritance on the AdminSDHolder object immediately. Use ADSI Edit or PowerShell to restore the default ACL with inheritance disabled: Set-Acl on CN=AdminSDHolder,CN=System,DC=... with SetAccessRuleProtection($true, $false).
