# AWS Certificate Manager (ACM) has invalid or failed certificate

ID: posture/detection-rules-aws-certificate-manager-acm-has-invalid-or-failed-certificate
Severity: Informational
Type: Detection
MITRE: T1685 (T1685) (T1685)
Tactics: TA0112 (TA0112) (TA0112)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

AWS Certificate Manager (ACM) certificates in an 'Invalid' or 'Failed' state pose a significant security risk. These certificates, failing validation within 72 hours or due to issues like incorrect domain requests or missing information, leave applications vulnerable. ACM certificates secure communication channels. An 'Invalid' or 'Failed' certificate renders these channels insecure, allowing attackers to intercept sensitive data during transit. This exposes the application to eavesdropping, man-in-the-middle attacks, and data breaches. Untrusted connections impact confidentiality and integrity. The impact of this misconfiguration can lead to data breaches, loss of sensitive information, and reputational damage. Maintaining valid ACM certificates ensures secure communication and compliance with security best practices. It protects sensitive data and prevents unauthorized access. To mitigate this, regularly monitor ACM certificates for 'Invalid' or 'Failed' status. Promptly investigate and remediate the root cause of failure. Delete invalid certificates and request replacements only for valid domains with complete contact information. Implement automated checks and alerts for certificate status changes.

## Response

Manual steps: ACM Certificate - Manual remediation steps: To delete Certificates: Sign into the AWS console In the console, select the specific region from region drop down on the top right corner, for which the alert is generated Go to Certificate Manager(ACM) service Choose the reported certificate Under 'Actions' drop-down click on 'Delete'
