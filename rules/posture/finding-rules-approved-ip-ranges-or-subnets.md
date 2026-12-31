# Approved IP ranges or subnets
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: WRIKE_ACCOUNT
FID: 160002889
FType: Approved IP ranges or subnets is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/approved-ip-ranges-or-subnets

## Description

This setting allows to add approved IP addresses and IP subnets, users are only able to log in and access using specific IP's. Recommended Value: At least [ 1 ]

## Remediation

Remediation Instructions: Log into the application. Click on the profile icon in the top right corner. Click on 'Settings'. Click on 'Security' from the left panel. Navigate to the 'Approved IP ranges or subnets' section. Click on the 'Add IP address' hyperlink. Enter the suggested value for Approved IP ranges or subnets. Click on the 'Add' button. Select the valid option listed under the 'Add IP address' hyperlink. Click on the 'Save changes' button.
