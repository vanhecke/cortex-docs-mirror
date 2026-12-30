# GCP Cloud Function has risky basic role assigned

ID: posture/detection-rules-gcp-cloud-function-has-risky-basic-role-assigned
Severity: Medium
Type: Detection
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Cloud Functions assigned overly permissive 'basic' roles pose a significant security risk. These roles grant extensive project access, increasing the impact of a compromise. GCP Cloud Functions utilize IAM roles to control access. 'Basic' roles, unlike more granular roles introduced later, provide broad permissions. An attacker gaining control of a Cloud Function with a 'basic' role could potentially access and modify all project resources, leading to data breaches or service disruptions. Exploiting this misconfiguration could result in complete project compromise, data exfiltration, unauthorized resource modification, or even complete service disruption. Using least privilege, by assigning only necessary permissions, significantly reduces the attack surface and limits the damage from a potential compromise. Remediate this by replacing 'basic' roles with custom roles granting only the necessary roles for the Cloud Function. Regularly review assigned roles to ensure continued adherence to the principle of least privilege. This mitigates risk by limiting potential damage from a compromised Cloud Function.

## Response

It is recommended to the principle of least privilege for granting access. To assign desired service account to the cloud funtion, please refer to the URL given below: https://cloud.google.com/functions/docs/securing/function-identity#individual To update priviledges granted to a service account, please refer to the URL given below: https://cloud.google.com/iam/docs/granting-changing-revoking-access
