# Allow users to add contacts
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOOM_ACCOUNT
FID: 160002320
FType: Allow users to add contacts is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/allow-users-to-add-contacts-zoom-account-c137541a-d9a5-455a-9a4f-1406c8b1dd75

## Description

Allows zoom users to add new contacts to their zoom account. Recommended Value: Should be equal to [ In the same organization ]

## Remediation

Remediation Instructions: From the profile page expand the 'Account Management' section of side navigation panel. Click 'Account Settings' from the expanded section. Click the General tab In the profile and contacts section toggle the switch for 'Allow users to add contacts' to on. Click enable on the pop-up that appears. Select 'In the same organization' from the radio buttons that appear below. Click the save button.
