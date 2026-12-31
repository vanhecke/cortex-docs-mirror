# Call forwarding and simultaneous ringing to external phone numbers
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_TEAMS_TENANT
FID: 160001463
FType: Call forwarding and simultaneous ringing to external phone numbers is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/call-forwarding-and-simultaneous-ringing-to-external-phone-numbers

## Description

Controls whether incoming calls can be forwarded to an external number or can ring an external number at the same time. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Log into the Microsoft Teams Admin portal (https://admin.teams.microsoft.com). Expand 'Voice' from left panel. Click on 'Calling policies'. Click on 'Global (Org-wide default)' policy name. Toggle the 'Call forwarding and simultaneous ringing to external phone numbers' to suggested value. Click on 'Save' button.
