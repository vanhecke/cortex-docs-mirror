# Ensure that mobile devices require complex passwords (Type = Alphanumeric)
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000328
FType: Mobile devices require complex passwords (Type = Alphanumeric) is not ensured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/ensure-that-mobile-devices-require-complex-passwords-type-alphanumeric

## Description

Require mobile devices to use complex, alphanumeric passwords to enhance security and prevent easy breaches. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: To set mobile device complex password profiles, use the Microsoft Intune admin center: Select Devices, then under Policy select Configuration profiles If there are no policies, select Create Policy. Set a Name for the policy, choose the appropriate Platform and select Device restrictions. In the Password section, ensure that Required password type is set to Alphanumeric. If the are existing policies, per each policy - Click on the policy name. Under Configuration settings click Edit. In the Password section, ensure that Required password type is set to Alphanumeric. Note: The required value to comply is not the default value.
