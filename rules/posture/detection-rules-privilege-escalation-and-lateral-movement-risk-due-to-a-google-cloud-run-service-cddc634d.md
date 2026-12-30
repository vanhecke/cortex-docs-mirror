# Privilege escalation and lateral movement risk due to a publicly exposed GCP Cloud Run Service with administrative permissions

ID: posture/detection-rules-privilege-escalation-and-lateral-movement-risk-due-to-a-google-cloud-run-service-cddc634d
Severity: High
Type: Detection
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Publicly exposed GCP Cloud Run Services with administrative permissions pose a significant security risk, enabling attackers to escalate privileges and move laterally within the environment. Attackers could exploit this attack path by leveraging the publicly accessible service to gain unauthorized access. This allows them to execute commands with elevated privileges, potentially leading to data exfiltration, service disruption, or complete account compromise. The risk is amplified by the administrative permissions granted to the service. Mitigation involves immediately restricting public access to the Cloud Run Service. This limits the attack surface and prevents unauthorized access. Re-evaluate and minimize the service's permissions, adhering to the principle of least privilege; only grant the necessary roles for its intended function. To prevent future occurrences, regularly review and audit all service accounts and their associated permissions. Employ robust security scanning and monitoring to detect and respond promptly to any unexpected public exposure of services with elevated privileges.

## Response

[PUBLIC_ACCESS] It is recommended to review and add appropriate, but restrictive roles before revoking access. Log in to the GCP console Navigate to the Cloud Run Go to 'Services' tab Select the required cloud run service Click on 'PERMISSIONS' button Filter for 'allUsers' Click on 'Remove principal' button (pencil icon) Select 'Remove allUsers from all roles on this resource. They may still have access via inherited roles.' Click 'Remove' Repeat steps 6-9 for 'allAuthenticatedUsers' [PERMISSION] Log in to the GCP console Navigate to the IAM service Find the binding between the service account used by the Cloud Run Service and the role granting administrative permissions. Remove the binding Create a new binding with predefined or custom role without risky permissions, if necessary. Repeat if there is a binding of the service account with another role granting administrative permissions.
