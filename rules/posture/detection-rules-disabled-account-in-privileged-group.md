# Disabled account in privileged group

ID: posture/detection-rules-disabled-account-in-privileged-group
Severity: Medium
Type: Detection
Tactics: TA0003 (TA0003) (TA0003), TA0004 (TA0004) (TA0004)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies disabled accounts that remain members of privileged groups. When an account is disabled, it should be removed from privileged groups to prevent accidental reactivation and simplify user management.

## Response

Remove the disabled account from all privileged groups. In Active Directory Users and Computers, open the account properties, go to the 'Member Of' tab, and remove the account from privileged groups such as Domain Admins, Enterprise Admins, etc. If the account is no longer needed, schedule it for deletion after a monitoring period.
