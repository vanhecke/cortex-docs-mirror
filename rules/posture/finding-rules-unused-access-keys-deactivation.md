# Unused Access Keys Deactivation
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SUMOLOGIC_INSTANCE
FID: 160002099
FType: Unused Access Keys Deactivation is not disabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/unused-access-keys-deactivation

## Description

API Access Keys will be automatically deactivated/disabled if they are unused or not modified for more than the number of days entered. Recommended Value: Should be equal to [ 30 Days ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'Administration' from the top panel. Navigate to on 'Account Security Settings'. Click on 'Policies' tab. Select the suggested value from 'Unused Access Keys Deactivation TIME' dropdown list.
