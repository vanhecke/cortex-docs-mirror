# Apps are configured to prevent active content from being embedded in CSV files that users download
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: SSPM
Assets: JUMPCLOUD_ORGANIZATION; SERVICENOW_INSTANCE
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/apps-are-configured-to-prevent-active-content-from-being-embedded-in-csv-files-that-users-download

## Description

Many apps provide functionality that allows users to export a CSV file containing data. However, if you do not enable the settings that prevent active content within CSV files, an attacker could use malicious instructions in the CSV file to hijack the user's system or exfiltrate data. This type of attack is known as CSV injection or Formula Injection.

## Remediation

JumpCloud: Jumpcloud Organization - Please follow steps below to remediate violation for : User Portal Settings: Enable read-only on the user portal’s profile page for all users., Please follow steps below to remediate violation for : User Portal Settings: Allow all users to enroll devices through the User Portal, Please follow steps below to remediate violation for : Password Manager: Export Data ServiceNow: Servicenow Instance - Please follow steps below to remediate violation for : Escape Excel Formula, Please follow steps below to remediate violation for : Enforce Field ACLs for Inbound Query Requests
