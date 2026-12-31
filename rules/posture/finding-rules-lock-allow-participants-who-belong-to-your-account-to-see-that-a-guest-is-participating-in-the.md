# Lock: Allow participants who belong to your account to see that a guest is participating in the meeting or webinar
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOOM_ACCOUNT
FID: 160002476
FType: Allow participants who belong to your account to see that a guest is participating in the meeting or webinar is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/lock-allow-participants-who-belong-to-your-account-to-see-that-a-guest-is-participating-in-the

## Description

Allow participants who belong to your account to see that a guest (someone who does not belong to your account) is participating in the meeting or webinar. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Go to your Zoom settings (zoom.us). Go to Account Management > Account Settings > Meeting tab. Under "In Meeting (Advanced)", find "Identify guest participants in the meeting/webinar". Toggle this setting.
