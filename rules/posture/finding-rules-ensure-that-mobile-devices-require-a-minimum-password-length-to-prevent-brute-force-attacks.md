# Ensure that mobile devices require a minimum password length to prevent brute force attacks

ID: posture/finding-rules-ensure-that-mobile-devices-require-a-minimum-password-length-to-prevent-brute-force-attacks
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Enforce a minimum password length on mobile devices to mitigate the risk of brute force attacks. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: To ensure that mobile devices require a complex password, use the Microsoft Intune admin center: Select Devices, then under Policy select Configuration profiles If there are no policies, select Create Policy. Set a Name for the policy, choose the appropriate Platform and select Device restrictions. In the Password section, ensure that Minimum password length is set to 6. In case there are existing policies - Per each policy, in the Password section, ensure that Minimum password length is set to 6. Note: The required value to comply is not the default value.
