# Warn users if their browser is out of date
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: CISCO_DUO_INSTANCE
FID: 160000830
FType: Warn users if their browser is out of date is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/warn-users-if-their-browser-is-out-of-date

## Description

Displays a warning message if a browser is not on the approved version list. Helps users stay secure by updating their browsers. Not a hard block but acts as a nudge. Recommended Value: Should be equal to [ Warn and block ]

## Remediation

Remediation Instructions: Log in to the Cisco Admin Portal using your administrator credentials. Click on Policies in the navigation menu. Navigate to the Browsers section. Enable the option to Warn users if their browser is out of date to notify users immediately when their browser version is outdated. Configure the policy to block users if their browser is more than 2 weeks out of date to prevent access from vulnerable browsers.
