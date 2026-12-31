# FTP - Allow regular (unencrypted) FTP
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: BOX_ORGANIZATION
FID: 160000718
FType: FTP - Allow regular (unencrypted) FTP is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/ftp-allow-regular-unencrypted-ftp

## Description

This setting prevents users from accessing their Box accounts via regular (unencrypted) FTP. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'Admin Console' at the bottom left corner. Click on 'Enterprise Settings' in the left menu. Click on 'Security' under the navigation tab. Navigate to the 'Uploads' section. Select the suggested value for 'Allow regular (unencrypted) FTP'. Click on the 'Save' button.
