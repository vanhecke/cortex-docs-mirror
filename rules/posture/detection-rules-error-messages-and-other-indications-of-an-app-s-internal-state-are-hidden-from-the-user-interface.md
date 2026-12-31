# Error messages and other indications of an app's internal state are hidden from the user interface
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT; MICROSOFT_TEAMS_TENANT; SERVICENOW_INSTANCE; ZOOM_ACCOUNT
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/error-messages-and-other-indications-of-an-app-s-internal-state-are-hidden-from-the-user-interface

## Description

Any time an error message, debug message, or search error displays in the user interface, it gives an attacker insight into how the app operates and provides opportunities for exploitations of any vulnerabilities or exfiltration of data from the app. To prevent this, make sure you enable settings that prevent the internal state of the app from being exposed.

## Remediation

Microsoft 365: Microsoft 365 Tenant - Please follow steps below to remediate violation for : Enable 'Safe DLL Search Mode' Microsoft Teams Tenant - Please follow steps below to remediate violation for : Immersive reader for messages, Please follow steps below to remediate violation for : Suggested replies ServiceNow: Servicenow Instance - Please follow steps below to remediate violation for : Disabling SQL error messages, Please follow steps below to remediate violation for : Turn Off Verbose SQL Error Messages for Import Processor, Please follow steps below to remediate violation for : Disable Locked Form Elements Debugging, Please follow steps below to remediate violation for : Disable SOAP Fault Stack Trace Display Zoom: Zoom Account - Please follow steps below to remediate violation for : Allow users to search GIF images from GIPHY when they compose messages, Please follow steps below to remediate violation for : Lock: Allow users to search GIF images from GIPHY when they compose messages
