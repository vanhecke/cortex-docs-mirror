# Prevent users to request a certificate valid for arbitrary users based on the certificate template (ESC1)

ID: posture/finding-rules-prevent-users-to-request-a-certificate-valid-for-arbitrary-users-based-on-the-certificate
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Prevent users from requesting certificates that are valid for arbitrary users based on the certificate template (ESC1). This helps prevent privilege escalation and unauthorized access. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Identify the vulnerable certificate template. Perform at least one of the following possible remediations: Disable the “Supply in the request” configuration. Remove EKU’s enabling user authentication (e.g Client Authentication). Remove overly permissive enrollment permissions, which allows any user to enroll certificate based on that certificate template. Enable “CA certificate manager approval” requirement.
