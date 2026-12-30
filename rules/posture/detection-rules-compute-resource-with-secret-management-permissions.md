# Compute Resource with Secret Management Permissions

ID: posture/detection-rules-compute-resource-with-secret-management-permissions
Severity: Low
Type: Detection
MITRE: T1078.004 (T1078.004) (T1078.004)
Tactics: TA0040 (TA0040) (TA0040)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies compute resources which have Secret Management permissions. Secret Management permissions grant extensive access to the environment's secrets and are generally not required by compute resources. Granting these permissions to a compute resource unnecessarily increases the blast radius in case of a compromise, assisting adversaries in potentially recovering proprietary information, authentication material and more, potentially aiding in lateral movement and privilege escalation across an entire estate. As compute resources are prone to attacks due to potential for accidental misconfigurations, they are often targeted by adversaries. As such, the minimal permissions for them to perform their intended purposes should be granted.

## Response

GCP: Google Compute Engine VM Instance - Modify associated service account permissions, Detach service account from compute resource Google Cloud Function - Change the Service Account associated with the Cloud Function, Modify associated service account permissions Google Cloud Run Service - Modify associated service account permissions, Modify the Service Account associated with the Cloud Run service AWS: EC2 Instance - Modify associated IAM role permissions, Detach IAM role from the EC2 instance Lambda Function - Modify IAM role associated with Lambda Function, Change the Lambda function execution role AZURE: Azure Virtual Machine - Detach associated User Assigned Identities from the virtual machine, Disable System Assigned Managed Identities for the virtual machine Azure App Service - Disable System Assigned Managed Identities for the application, Detach associated User Assigned Identities from the app service OCI: OCI Compute Instance - Modify IAM policy statements for the associated dynamic group, Remove compute instance from the dynamic group
