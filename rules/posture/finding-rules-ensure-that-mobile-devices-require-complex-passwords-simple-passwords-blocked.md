# Ensure that mobile devices require complex passwords (Simple Passwords = Blocked)

ID: posture/finding-rules-ensure-that-mobile-devices-require-complex-passwords-simple-passwords-blocked
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Block the use of simple passwords on mobile devices to ensure robust password security. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: To set mobile device management profiles, use the Microsoft Intune admin center: Select Devices, then under Policy select Configuration profiles If there are no policies, select Create Policy. Set a Name for the policy, choose MacOS in the Platform and under Profile type select Device restrictions. Click on the new policy name. Under Configuration settings click Edit. In the Password section, ensure that Simple Passwords is set to Blocked. If there are existing policies, per each MacOS policy - Click on the policy name. Under Configuration settings click Edit. In the Password section, ensure that Simple Passwords is set to Blocked. Note: this setting is only for MacOS policies.
