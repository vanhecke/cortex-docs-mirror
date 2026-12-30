# Privileged account with no adminCount attribute set

ID: posture/detection-rules-privileged-account-with-no-admincount-attribute-set
Severity: Low
Type: Detection
Tactics: TA0003 (TA0003) (TA0003), TA0112 (TA0112) (TA0112)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies privileged accounts that do not have the adminCount attribute set to 1. The adminCount attribute should be automatically set by the Security Descriptor Propagator (SDProp) process for all members of privileged groups. A missing adminCount on a privileged account may indicate that the SDProp process is not functioning correctly or the account's security descriptor is not being protected.

## Response

Investigate why the adminCount attribute is not set on this privileged account. Verify that the SDProp process is running correctly on the PDC emulator. Manually trigger SDProp by modifying the RunProtectAdminGroupsTask attribute on the PDC emulator's rootDSE object. If the issue persists, check for AdminSDHolder configuration problems.
