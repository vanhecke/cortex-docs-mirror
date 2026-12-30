# GPO with reversible password encryption

ID: posture/detection-rules-gpo-with-reversible-password-encryption
Severity: High
Type: Detection
MITRE: T1003 (T1003) (T1003)
Tactics: TA0006 (TA0006) (TA0006)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies GPOs that enable the 'Store passwords using reversible encryption' policy. When enabled, passwords are stored in a format that can be recovered to plaintext, making them trivially retrievable via a DCSync attack or direct access to the AD database.

## Response

Disable the 'Store passwords using reversible encryption' setting in the GPO. Open the Group Policy Management Console, navigate to the GPO, and set Computer Configuration > Policies > Windows Settings > Security Settings > Account Policies > Password Policy > 'Store passwords using reversible encryption' to Disabled. After disabling, all users affected by this policy should change their passwords.
