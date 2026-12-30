# Computer account in a privileged group

ID: posture/detection-rules-computer-account-in-a-privileged-group
Severity: Medium
Type: Detection
Tactics: TA0004 (TA0004) (TA0004), TA0003 (TA0003) (TA0003)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies computer accounts that are members of privileged Active Directory groups. Computer accounts rarely need elevated domain privileges, and their presence in these groups may indicate an attacker attempting to blend in or maintain persistence.

## Response

Remove the computer account from the privileged group(s). Computer accounts rarely require elevated domain privileges. Review the group membership and remove the computer from any privileged groups such as Domain Admins, Enterprise Admins, or Schema Admins unless there is a documented business justification.
