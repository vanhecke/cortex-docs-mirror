# Compute Resource with Basic Role Assignment is Publicly Accessible

ID: posture/detection-rules-compute-resource-with-basic-role-assignment-is-publicly-accessible
Severity: High
Type: Detection
MITRE: T1190 (T1190) (T1190)
Tactics: TA0001 (TA0001) (TA0001)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies compute resources which are assigned a basic role and publicly accessible. This could allow an initial access vector to potential adversaries with substantial impact due to the broad permissions generally granted by basic roles.

## Response

GCP: Google Compute Engine VM Instance - Modify associated service account permissions, Detach service account from compute resource, Remove the public access rules from the VM Google Cloud Function - Change the Service Account associated with the Cloud Function, Modify associated service account permissions Google Cloud Run Service - Modify associated service account permissions, Modify the Service Account associated with the Cloud Run service AZURE: Azure Virtual Machine - Detach associated User Assigned Identities from the virtual machine, Disable System Assigned Managed Identities for the virtual machine Azure App Service - Disable System Assigned Managed Identities for the application, Detach associated User Assigned Identities from the app service
