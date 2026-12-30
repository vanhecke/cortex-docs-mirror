# Computer account with old password

ID: posture/detection-rules-computer-account-with-old-password
Severity: Low
Type: Detection
Tactics: TA0006 (TA0006) (TA0006)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies computer accounts with passwords that have not been changed for over 90 days. Computer accounts should automatically rotate their passwords every 30 days. Failure to do so could indicate evidence of tampering or legacy system misconfigurations.

## Response

Investigate why the computer account has not rotated its password. Verify the machine is still active and connected to the domain. If the machine is decommissioned, disable or remove the computer account. If the machine is active, reset the computer account password using 'Reset-ComputerMachinePassword' or rejoin the machine to the domain.
