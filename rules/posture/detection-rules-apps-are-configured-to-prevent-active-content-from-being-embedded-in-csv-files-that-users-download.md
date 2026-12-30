# Apps are configured to prevent active content from being embedded in CSV files that users download

ID: posture/detection-rules-apps-are-configured-to-prevent-active-content-from-being-embedded-in-csv-files-that-users-download
Severity: Low
Type: Detection
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Many apps provide functionality that allows users to export a CSV file containing data. However, if you do not enable the settings that prevent active content within CSV files, an attacker could use malicious instructions in the CSV file to hijack the user's system or exfiltrate data. This type of attack is known as CSV injection or Formula Injection.

## Response

JumpCloud: Jumpcloud Organization - Please follow steps below to remediate violation for : User Portal Settings: Enable read-only on the user portal’s profile page for all users., Please follow steps below to remediate violation for : User Portal Settings: Allow all users to enroll devices through the User Portal, Please follow steps below to remediate violation for : Password Manager: Export Data ServiceNow: Servicenow Instance - Please follow steps below to remediate violation for : Escape Excel Formula, Please follow steps below to remediate violation for : Enforce Field ACLs for Inbound Query Requests
