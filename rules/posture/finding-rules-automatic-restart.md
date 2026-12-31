# Automatic Restart
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: AUTOMOX_ORGANIZATION
FID: 160002995
FType: Automatic Restart is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/automatic-restart

## Description

This is selected by default. This means that after an update, the device automatically restarts the operating system. Recommended Value: Should be equal to [ Do not enable automatic restart after updates are installed ]

## Remediation

Remediation Instructions: Login to 'Automox' application Click on 'Automate' dropdown on top menu Click on 'Policies' Edit or Add policy Navigate to 'Automatic Restart' Select recommended option for setting for 'Automatic Restart'
