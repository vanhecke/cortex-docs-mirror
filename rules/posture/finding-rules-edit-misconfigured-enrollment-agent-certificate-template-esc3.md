# Edit misconfigured enrollment agent certificate template (ESC3)

ID: posture/finding-rules-edit-misconfigured-enrollment-agent-certificate-template-esc3
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Edit misconfigured enrollment agent certificate template (ESC3) to ensure proper configuration and prevent unauthorized delegation of certificate enrollment rights. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Identify the vulnerable certificate template. Perform at least one of the following possible remediations: Remove enrollment agent EKU. Remove overly permissive enrollment permissions, which allows any user to enroll certificate based on that certificate template. Enable “CA certificate manager approval” requirement.
