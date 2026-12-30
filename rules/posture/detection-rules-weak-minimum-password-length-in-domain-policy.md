# Weak minimum password length in domain policy

ID: posture/detection-rules-weak-minimum-password-length-in-domain-policy
Severity: Medium
Type: Detection
MITRE: T1110 (T1110) (T1110)
Tactics: TA0006 (TA0006) (TA0006)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies Active Directory domains where the minimum password length policy is set to less than 8 characters. Short passwords are easier to guess or brute-force, increasing the risk of account compromise.

## Response

Increase the minimum password length to at least 8 characters (12 or more is recommended). This can be configured via Group Policy: Computer Configuration > Policies > Windows Settings > Security Settings > Account Policies > Password Policy > Minimum password length. Alternatively, use PowerShell: Set-ADDefaultDomainPasswordPolicy -MinPasswordLength 8. Ensure the change is applied to the Default Domain Policy GPO or the appropriate GPO linked to the domain.
