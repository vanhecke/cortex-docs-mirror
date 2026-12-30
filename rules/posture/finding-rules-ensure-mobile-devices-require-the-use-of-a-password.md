# Ensure mobile devices require the use of a password

ID: posture/finding-rules-ensure-mobile-devices-require-the-use-of-a-password
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Mandate the use of passwords on all mobile devices to secure access. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: To set mobile device management profiles, use the Microsoft Intune admin center: Select Devices, then under Policy select Configuration profiles If there are no policies, select Create Policy. Set a Name for the policy, choose the appropriate Platform and under Profile type select Device restrictions. Click on the new policy name. Under Configuration settings click Edit. In the Password section, ensure that Password is set to Require. If there are existing policies, per each policy - Select the policy by clicking on it. Select Edit next to Configuration settings. In the Password section, ensure that Password is set to Require.
