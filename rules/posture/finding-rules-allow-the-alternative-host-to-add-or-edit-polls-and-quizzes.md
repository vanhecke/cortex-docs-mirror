# Allow the alternative host to add or edit polls and quizzes
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOOM_ACCOUNT
FID: 160002396
FType: Allow the alternative host to add or edit polls and quizzes is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/allow-the-alternative-host-to-add-or-edit-polls-and-quizzes

## Description

Whether to allow the alternative host to add or edit polls and quizzes. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Go to zoom.us and sign in with admin credentials. Click "Account Management" then "Account Settings". Click the "Meeting" tab. Under "In Meeting (Basic)", locate the setting "Meeting Polls/Quizzes". Toggle the "Meeting Polls/Quizzes" setting. Below the main "Meeting Polls/Quizzes" toggle, you'll see the option "Allow alternative host to add or edit polls and quizzes". Check the box next to "Allow alternative host to add or edit polls and quizzes". This is the key setting that allows alternative hosts to manage polls.
