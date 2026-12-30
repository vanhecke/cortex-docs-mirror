# Compute Resource with Service Account Impersonation Permissions is Publicly Accessible

ID: posture/detection-rules-compute-resource-with-service-account-impersonation-permissions-is-publicly-accessible
Severity: High
Type: Detection
MITRE: T1190 (T1190) (T1190)
Tactics: TA0001 (TA0001) (TA0001)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies compute resources which are granted service account impersonation permissions and publicly accessible. This could allow an initial access vector to potential adversaries with access to impersonate service accounts within the environment, enhancing the blast radius.

## Response

GCP: Google Compute Engine VM Instance - Modify associated service account permissions, Detach service account from compute resource Google Cloud Function - Change the Service Account associated with the Cloud Function, Modify associated service account permissions Google Cloud Run Service - Modify associated service account permissions, Modify the Service Account associated with the Cloud Run service AWS: EC2 Instance - Modify associated IAM role permissions, Detach IAM role from the EC2 instance Lambda Function - Modify IAM role associated with Lambda Function, Change the Lambda function execution role AZURE: Azure Virtual Machine - Detach associated User Assigned Identities from the virtual machine, Disable System Assigned Managed Identities for the virtual machine Azure App Service - Disable System Assigned Managed Identities for the application, Detach associated User Assigned Identities from the app service
