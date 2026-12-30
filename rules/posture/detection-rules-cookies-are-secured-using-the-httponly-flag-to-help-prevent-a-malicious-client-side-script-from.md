# Cookies are secured using the HttpOnly flag to help prevent a malicious client-side script from accessing the cookie

ID: posture/detection-rules-cookies-are-secured-using-the-httponly-flag-to-help-prevent-a-malicious-client-side-script-from
Severity: Low
Type: Detection
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

When the HTTP only flag is set on a cookie, the cookie cannot be used in a script; it can only be used in HTTP requests and responses. This prevents attackers from stealing the cookie and using it in a cross-site scripting (XSS) attack.

## Response

Microsoft 365: Microsoft Teams Tenant - Please follow steps below to remediate violation for : Anonymous users and dial-in callers can start a meeting Salesforce: Salesforce Organization - Please follow steps below to remediate violation for : Apply CSP directives for less common browsers ServiceNow: Servicenow Instance - Please follow steps below to remediate violation for : Disable Legacy JQuery Behavior, Please follow steps below to remediate violation for : Disable Secure Cookie Debugging
