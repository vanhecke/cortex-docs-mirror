# GPO modifiable by any user

ID: posture/detection-rules-gpo-modifiable-by-any-user
Severity: Critical
Type: Detection
MITRE: T1098 (T1098) (T1098)
Tactics: TA0004 (TA0004) (TA0004), TA0008 (TA0008) (TA0008)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies Group Policy Objects where Everyone or Authenticated Users have modify permissions. This allows any domain user to push malicious settings via the GPO.

## Response

Remove modify permissions from Everyone and Authenticated Users on the GPO. Only authorized administrators should have write access to Group Policy Objects. Use Group Policy Management Console to review and fix the delegation settings.
