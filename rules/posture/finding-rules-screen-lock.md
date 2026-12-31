# Screen lock
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: CISCO_DUO_INSTANCE
FID: 160000838
FType: Screen lock is not required
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/screen-lock

## Description

Requires a screen lock (PIN, password, pattern) on devices before allowing access. Prevents unauthorized physical access. Recommended Value: Should be equal to [ Block authentication from devices without a screen lock ]

## Remediation

Remediation Instructions: Log in to the Cisco Admin Portal using your administrator credentials. Click on Policies in the navigation menu. Navigate to the Screen Lock section. Select Block authentication from devices without a screen lock Click Save to apply the setting.
