# Edit overly permissive Certificate Template with privileged EKU (Any purpose EKU or No EKU) (ESC2)

ID: posture/finding-rules-edit-overly-permissive-certificate-template-with-privileged-eku-any-purpose-eku-or-no-eku-esc2
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Edit overly permissive Certificate Templates with privileged EKU (Any purpose EKU or No EKU) (ESC2) to prevent the misuse of certificates for unintended purposes, such as code signing or authentication. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Identify the vulnerable certificate template. Perform at least one of the following possible remediations: Remove EKU’s enabling arbitrary usage (e.g. Any purpose). Remove overly permissive enrollment permissions, which allows any user to enroll certificate based on that certificate template. Enable “CA certificate manager approval” requirement.
