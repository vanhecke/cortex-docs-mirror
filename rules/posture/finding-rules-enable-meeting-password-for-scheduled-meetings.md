# Enable meeting password for scheduled meetings
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: RINGCENTRAL_ACCOUNT
FID: 160002782
FType: Meeting password for scheduled meetings is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-meeting-password-for-scheduled-meetings

## Description

Setting up a meeting password in RingCentral Meetings helps secure meetings and limits unintended participants from joining. Those who want to join using methods other than the meeting invite URL will be prompted to enter a password before successfully joining the meeting. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Click on 'Meetings' in the menu bar. Click on 'Meeting Settings'. Navigate to the 'Security' section. Toggle the 'Enable meeting password for scheduled meetings' to the suggested value.
