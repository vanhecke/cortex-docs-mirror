# Computer without LAPS configured

ID: posture/detection-rules-computer-without-laps-configured
Severity: Medium
Type: Detection
Tactics: TA0008 (TA0008) (TA0008), TA0006 (TA0006) (TA0006)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies computers that do not have the Local Administrator Password Solution (LAPS) configured. Without LAPS, local administrator passwords may be static or reused across machines, creating a significant risk for lateral movement.

## Response

Deploy the Local Administrator Password Solution (LAPS) to this computer. For Windows LAPS (built-in to Windows 10/11 and Server 2019+), configure via Group Policy: Computer Configuration > Administrative Templates > System > LAPS. For legacy LAPS, install the LAPS MSI and configure the GPO extension.
