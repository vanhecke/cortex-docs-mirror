# Certificate validity is monitored and expired certificates are removed to ensure secure access

ID: posture/detection-rules-certificate-validity-is-monitored-and-expired-certificates-are-removed-to-ensure-secure-access
Severity: Low
Type: Detection
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Certificates enable you to authenticate users and encrypt data, so it is important to ensure the validity of the certificates used in your SaaS apps. Make sure you set your apps to alert you when your certificates expire so you can remove or renew them. Expired certificates open you up to a variety of risks, including breaches caused by impersonation attacks, outages, and vulnerability to attack due to encrypted threats.

## Response

Jamf Pro: JamfPro Instance - Please follow steps below to remediate violation for : When the built-in certificate authority is renewed [Computers], Please follow steps below to remediate violation for : When the built-in certificate authority is renewed [Devices], Please follow steps below to remediate violation for : 180 days before the MDM profile expires [ Devices], Please follow steps below to remediate violation for : Skip certificate installation during enrollment Microsoft 365: Microsoft 365 Tenant - Please follow steps below to remediate violation for : Edit insecure certificate enrollment IIS endpoints (ESC8), Please follow steps below to remediate violation for : Edit vulnerable Certificate Authority setting (ESC6) ServiceNow: Servicenow Instance - Please follow steps below to remediate violation for : Do Not Use Demo Certificates for Active SAML Configurations
