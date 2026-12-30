# Ensure that mobile device password reuse is prohibited

ID: posture/finding-rules-ensure-that-mobile-device-password-reuse-is-prohibited
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Prohibit the reuse of passwords on mobile devices to enhance security and prevent repeated breaches. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: To set mobile device password reuse is prohibited, go to the Microsoft Intune admin center: Select Devices and then under Policy select Configuration profiles. If there are no configurations - select Create profile. Set a Name for the policy, choose the appropriate Platform and select Device restrictions. In the Password section, ensure that Prevent reuse of previous passwords is set to 5 or above. If there is existing configuration - Select the policy by clicking on its name. Click Edit next to Configuration settings. Under Password change Prevent reuse of previous passwords and set to 5 or above.
