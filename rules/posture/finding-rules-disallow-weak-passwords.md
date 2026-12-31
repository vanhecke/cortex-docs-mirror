# Disallow weak passwords
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SUMOLOGIC_INSTANCE
FID: 160002094
FType: Disallow weak passwords is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/disallow-weak-passwords

## Description

Users will not be able to save a password if Sumo Logic determines it is weak. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Navigate to the 'Administration' option from the left panel. Navigate to on 'Account Security Settings'. Click on the 'Password Policy' tab. Select the suggested value from the 'Disallow weak passwords'. Scroll down and click on the 'Update' button.
