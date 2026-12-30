# Domain Controller with old password

ID: posture/detection-rules-domain-controller-with-old-password
Severity: Medium
Type: Detection
Tactics: TA0006 (TA0006) (TA0006)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies Domain Controller machine accounts whose password has not been reset in over 45 days. Machine accounts with older passwords could indicate a DC that is no longer functioning in the domain. In addition, DCs with older machine account passwords could be more easily taken over.

## Response

Investigate the Domain Controller to determine why its machine account password has not been rotated. Verify the DC is functioning correctly and connected to the domain. If the DC is no longer needed, demote and decommission it. For active DCs, force a password reset using 'netdom resetpwd' or 'Reset-ComputerMachinePassword'.
