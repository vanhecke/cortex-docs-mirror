# Ensure that mobile devices are set to never expire passwords

ID: posture/finding-rules-ensure-that-mobile-devices-are-set-to-never-expire-passwords
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Configure mobile devices so that passwords do not expire, reducing the risk of password fatigue and frequent password changes. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: To ensure that mobile devices are set to never expire passwords: Use the Microsoft Intune admin center Select Devices, then under Policy. select Configuration profiles Review the list of profiles. From there, go to the device policies page to remove any device security policies that expire passwords. Note: The default configuration is sufficient.
