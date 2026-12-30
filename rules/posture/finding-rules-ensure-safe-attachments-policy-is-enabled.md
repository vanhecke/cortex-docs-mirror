# Ensure Safe Attachments policy is enabled

ID: posture/finding-rules-ensure-safe-attachments-policy-is-enabled
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Ensure the Safe Attachments policy is enabled to protect against malicious attachments. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: To enable the Safe Attachments policy: Navigate to Microsoft 365 Defender https://security.microsoft.com. Click to expand E-mail & Collaboration select Policies & rules. On the Policies & rules page select Threat policies. Under Policies select Safe Attachments. Click + Create. Create a Policy Name and Description, and then click Next. Select all valid domains and click Next. Select Block. Quarantine policy is AdminOnlyAccessPolicy. Leave Enable redirect unchecked. Click Next and finally Submit.
