# Team visibility
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: LOKALISE_ORGANIZATION
FID: 160002733
FType: Team visibility is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/team-visibility

## Description

The setting allows newly registered users to join existing teams on the application. Recommended Value: Should be equal to [ Invite only ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'profile icon' at the bottom left panel. Select the team. Click on 'Team settings' option. Click on 'Advanced Security' from the extended left panel. Navigate to 'Team Visibility' section. Click on 'Verify your email and domain'. Enter the mandatory details in the textbox of the dialogue box as per the suggested value. Click on the 'send verification link' button.
