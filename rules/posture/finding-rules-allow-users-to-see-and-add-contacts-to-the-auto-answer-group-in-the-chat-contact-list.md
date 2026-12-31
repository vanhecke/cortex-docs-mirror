# Allow users to see and add contacts to the auto-answer group in the chat contact list
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOOM_ACCOUNT
FID: 160002363
FType: Allow users to see and add contacts to the auto-answer group in the chat contact list is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/allow-users-to-see-and-add-contacts-to-the-auto-answer-group-in-the-chat-contact-list

## Description

Enable users to see and add contacts to the auto-answer group in the chat contact list. Any call from members of this group will automatically be answered. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Go to zoom.us and sign in with admin credentials. Click "Account Management" then "Account Settings." Click the "Phone" tab. Scroll down to find the "Auto-answer group" section. Toggle this setting.
