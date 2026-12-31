# Mobile Passcode Enforcement Policy
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SYNCPLICITY_ORGANIZATION
FID: 160002845
FType: Mobile Passcode Enforcement Policy is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/mobile-passcode-enforcement-policy

## Description

This setting allows for extra security and safety, enforces the use of a passcode on mobile clients, and optionally enforces the remote wipe of mobile clients when users enter the incorrect passcode too many times. Recommended Value: Should be equal to [ Require users to enter a passcode to access the Syncplicity app on their mobile devices ]

## Remediation

Remediation Instructions: Log into the application. Click on 'Admin' in the top right corner. Click on 'Policies'. Click on the 'Policy Sets' tab. Click on the policy set name from the list. Expand the 'Mobile Apps' section under policies. Click on 'Security' to expand. Navigate to the 'Mobile Passcode Enforcement Policy'. Select the suggested value from the options listed. Select option 'Remote wipe after the following failed attempts'. Enter the number of failed attempts into the textbox. Select option 'Only require users to re-enter passcode every'. Enter the numeric value into the text field. Click on the 'Save' button.
