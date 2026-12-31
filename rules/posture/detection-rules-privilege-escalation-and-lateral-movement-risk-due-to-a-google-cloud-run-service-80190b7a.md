# Privilege escalation and lateral movement risk due to a publicly exposed GCP Cloud Run Service with basic role assigned
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: GOOGLE_CLOUD_RUN_SERVICE
Clouds: GCP
FID: 60001410
FType: Privilege escalation and lateral movement risk due to a publicly exposed GCP Cloud Run Service with basic role assigned
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/privilege-escalation-and-lateral-movement-risk-due-to-a-google-cloud-run-service-80190b7a

## Description

Publicly exposed GCP Cloud Run Services with basic roles ('Viewer', 'Editor', 'Owner') assigned pose a significant privilege escalation and lateral movement risk. Attackers could exploit this attack path to gain unauthorized access and perform malicious actions within the cloud environment. Attackers might leverage publicly accessible Cloud Run services with overly permissive roles to gain initial access. Successful exploitation could lead to unauthorized data access, modification, or deletion, and further lateral movement within the GCP environment. This compromises data confidentiality, integrity, and availability. Mitigate this risk by immediately reviewing and restricting access to the Cloud Run service. Grant only the least privilege necessary; replace basic roles with more granular, role-based access control (RBAC) configurations. This minimizes the attack surface and limits potential damage from compromised credentials. Restrict public access to the Cloud Run service. Implement robust network security controls, such as firewalls and intrusion detection systems, to monitor and prevent unauthorized access attempts. Prioritize implementing least privilege access and regularly audit role assignments.

## Remediation

[PUBLIC_ACCESS] It is recommended to review and add appropriate, but restrictive roles before revoking access. Log in to the GCP console Navigate to the Cloud Run Go to 'Services' tab Select the required cloud run service Click on 'PERMISSIONS' button Filter for 'allUsers' Click on 'Remove principal' button (pencil icon) Select 'Remove allUsers from all roles on this resource. They may still have access via inherited roles.' Click 'Remove' Repeat steps 6-9 for 'allAuthenticatedUsers' [PERMISSION] Log in to the GCP console Navigate to the IAM service Find the binding between the service account used by the Cloud Run Service and the GCP basic role Remove the binding Create a new binding with predefined or custom role without risky permissions, if necessary. Repeat if there is a binding of the service account with another GCP basic role
