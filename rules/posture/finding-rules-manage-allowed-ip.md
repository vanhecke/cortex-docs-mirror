# Manage Allowed IP
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: COUCHBASE_ORGANIZATION
FID: 160000868
FType: Manage Allowed IP is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/manage-allowed-ip

## Description

This setting allows clusters to connect to trusted IP addresses. This protects the clusters from untrusted IP addresses by restricting the access. Recommended Value: At least [ 1 ]

## Remediation

Remediation Instructions: Log into the application Click on the profile icon in the upper right corner Click on 'Organizations' Click on the 'Organization name' Under the 'Databases' tab, click on the 'Database name' Click on the 'Settings' tab Navigate to the 'Networking' section, click on 'Allowed IP Addresses' from the left panel Add Allowed IP As per Suggested Value.
