# Increase Maximum Upload Size
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: WORKDAY_TENANT
FID: 160002206
FType: Increase Maximum Upload Size is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/increase-maximum-upload-size

## Description

This option enables tenants to increase the maximum file size from 2Gb to 4Gb for SCORM files and 20Gb for video files. Select to increase the size limit of media files users can upload. Workday Media scans files for viruses only if the file size is 2Gb or smaller. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. With the search bar in the top right corner, search for Edit tenant setup - system. Go to "Increase Maximum Upload Size". Select the suggested value. Click on "OK" button at the bottom.
