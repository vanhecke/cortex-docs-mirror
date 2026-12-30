# Apps are configured to block redirects to unknown URLs to prevent phishing attacks

ID: posture/detection-rules-apps-are-configured-to-block-redirects-to-unknown-urls-to-prevent-phishing-attacks
Severity: High
Type: Detection
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Oftentimes SaaS apps redirect users to other URLs, for example uplon login or logout. However, it is easy for attackers to modify URLs to instead take users to a malicious site. To prevent these types of attacks, make sure your apps are configured to validate all external URLs and/or block access to unknown URLs.

## Response

Microsoft 365: Microsoft Teams Tenant - Please follow steps below to remediate violation for : AllowCallRedirect Salesforce: Salesforce Organization - Please follow steps below to remediate violation for : Block Redirect to Unknown URL, Please follow steps below to remediate violation for : Use local storage for logout URL ServiceNow: Servicenow Instance - Please follow steps below to remediate violation for : URL Whitelist For Logout Redirects, Please follow steps below to remediate violation for : Enforce Secure Referrer Policy
