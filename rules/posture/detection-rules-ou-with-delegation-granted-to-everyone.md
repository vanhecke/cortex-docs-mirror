# OU with delegation granted to Everyone

ID: posture/detection-rules-ou-with-delegation-granted-to-everyone
Severity: High
Type: Detection
MITRE: T1098 (T1098) (T1098)
Tactics: TA0004 (TA0004) (TA0004), TA0003 (TA0003) (TA0003)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies Organizational Units where delegation has been granted to Everyone or Authenticated Users. This misconfiguration allows all domain users to modify objects within the OU.

## Response

Review and remove the delegation granted to Everyone or Authenticated Users on the OU. Use Active Directory Users and Computers to open the Delegation tab on the OU and remove entries for these groups. Replace with a more targeted security group if delegation is needed.
