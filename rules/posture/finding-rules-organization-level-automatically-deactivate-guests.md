# Organization level: Automatically deactivate Guests
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MIRO_ORGANIZATION
FID: 160001263
FType: Automatically deactivate Guests is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/organization-level-automatically-deactivate-guests

## Description

A guest is a non-organization member who is invited to share and participate in board activity. You can configure Miro to automatically deactivate guests when they become inactive. Guests not active within the last 30 days will be deactivated automatically. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'profile icon' from the top right corner. Click on the 'Admin Console' menu. In the Admin panel, click on 'Security' from the left-hand menu. Navigate to the 'Sharing' section under Security settings. Scroll down to the 'Invitation' section. Toggle the 'Automatically deactivate Guests' option as per the suggested value.
