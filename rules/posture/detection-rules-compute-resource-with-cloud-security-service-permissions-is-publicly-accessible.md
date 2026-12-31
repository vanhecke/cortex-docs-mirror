# Compute Resource with Cloud Security Service Permissions is Publicly Accessible
Sev: High
Type: Detection
Cat: IDENTITY
Module: CIEM
Assets: AZURE_APP_SERVICE; AZURE_VIRTUAL_MACHINE; EC2_INSTANCE; GOOGLE_CLOUD_FUNCTION; GOOGLE_CLOUD_RUN_SERVICE; GOOGLE_COMPUTE_ENGINE_VM_INSTANCE; LAMBDA_FUNCTION
Clouds: AWS; AZURE; GCP
FID: 40005504
FType: Compute resource with cloud security service permissions is publicly accessible found
GenFinding: yes
Tactic: TA0001 (TA0001)
Tech: T1190 (T1190)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/compute-resource-with-cloud-security-service-permissions-is-publicly-accessible

## Description

Identifies compute resources which are granted cloud security service permissions and publicly accessible. This could allow an initial access vector to potential adversaries with access to security services within the environment, potentially allowing the adversary to alter security configurations thus enhancing the blast radius.

## Remediation

GCP: Google Compute Engine VM Instance - Modify associated service account permissions, Detach service account from compute resource Google Cloud Function - Change the Service Account associated with the Cloud Function, Modify associated service account permissions Google Cloud Run Service - Modify associated service account permissions, Modify the Service Account associated with the Cloud Run service AWS: EC2 Instance - Modify associated IAM role permissions, Detach IAM role from the EC2 instance Lambda Function - Modify IAM role associated with Lambda Function, Change the Lambda function execution role AZURE: Azure Virtual Machine - Detach associated User Assigned Identities from the virtual machine, Disable System Assigned Managed Identities for the virtual machine Azure App Service - Disable System Assigned Managed Identities for the application, Detach associated User Assigned Identities from the app service
