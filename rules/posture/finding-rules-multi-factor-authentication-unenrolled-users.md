# Multi-factor Authentication Unenrolled users
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: CISCO_DUO_INSTANCE
FID: 160000806
FType: Multi-factor Authentication Unenrolled users is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/multi-factor-authentication-unenrolled-users

## Description

Improve the security of your Duo account by minimizing the number of users that exist with no enrolled authentication methods. Enable the Set a new or existing user's status to Locked Out if they haven't registered a device in a set length of time option to automatically lock out users who haven't completed enrollment within the period you specify. We recommend that you set this to 30 days and mention this time frame in any enrollment emails or messages you send to users. If a user is locked out by this process, they will need to contact a Duo administrator to have their status changed back to "Active" so they can complete enrollment. Once changed to "Active" status, users have 3 days to enroll, or they will be locked out again. Note that when you enable this setting it will act upon any existing unenrolled users who have exceeded the number of days specified. Recommended Value: Should be in range of [ 1 ] to [ 7 ]

## Remediation

Remediation Instructions: Log in to the Cisco Admin Portal. Click on Settings. Click on Lockout and Fraud, then move to Multi-Factor Authentication. Go to Unenrolled Users. Set status to Locked Out if a new or existing user hasn't registered a device within 7 days.
