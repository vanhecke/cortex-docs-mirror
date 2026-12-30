# DC permits logon to standard users via GPO

ID: posture/detection-rules-dc-permits-logon-to-standard-users-via-gpo
Severity: High
Type: Detection
MITRE: T1098 (T1098) (T1098)
Tactics: TA0006 (TA0006) (TA0006), TA0008 (TA0008) (TA0008)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Detects Group Policy Objects linked to the Domain Controllers OU that grant interactive or remote interactive logon rights to Everyone or Authenticated Users. Standard users should not be able to log on to domain controllers.

## Response

Review the GPO logon rights and remove Everyone and Authenticated Users from the 'Allow log on locally' and 'Allow log on through Remote Desktop Services' user rights assignments. Only administrators and authorized service accounts should be able to log on to domain controllers. Use Group Policy Management Console to edit the GPO under Computer Configuration > Policies > Windows Settings > Security Settings > Local Policies > User Rights Assignment.
