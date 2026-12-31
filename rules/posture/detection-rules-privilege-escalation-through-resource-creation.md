# Privilege Escalation Through Resource Creation
Sev: High
Type: Detection
Cat: IDENTITY
Module: CIEM
Assets: ACTIVE_DIRECTORY_SERVICE_PRINCIPAL_APP; AWS_IAM_ROLE; AWS_IAM_USER; AZURE_ACTIVE_DIRECTORY_USER; AZURE_APP_SERVICE; AZURE_MANAGED_IDENTITY_USER_ASSIGNED_IDENTITIES; AZURE_VIRTUAL_MACHINE; EC2_INSTANCE; GOOGLE_CLOUD_FUNCTION; GOOGLE_CLOUD_IAM_SERVICE_ACCOUNT; GOOGLE_CLOUD_RUN_SERVICE; GOOGLE_COMPUTE_ENGINE_VM_INSTANCE; GOOGLE_DOMAIN_USERS; LAMBDA_FUNCTION
Clouds: AWS
FID: 40005048
FType: Privilege escalation through resource creation found
GenFinding: yes
Tactic: TA0004 (TA0004)
Tech: T1078.004 (T1078.004)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/privilege-escalation-through-resource-creation

## Description

Identifies entities which are granted a combination of permissions that when used in conjunction, could allow the creation of resources in order to gain additional permissions. This introduces unnecessary risk to the environment, adding a potential privilege escalation path to be exploited by adversaries.

## Remediation

AZURE: Azure Active Directory User - Remove the Azure AD User from groups that grant the violating permissions, Revoke violating role assignments from the Azure AD User Active Directory Service Principal App - Remove permissions from the application Azure Managed Identity User Assigned Identities - Remove permissions from the managed identity Azure Virtual Machine - Detach associated User Assigned Identities from the virtual machine, Disable System Assigned Managed Identities for the virtual machine Azure App Service - Disable System Assigned Managed Identities for the application, Detach associated User Assigned Identities from the app service AWS: AWS IAM User - Remove the violating permissions from the user AWS IAM Role - Remove permissions from the Role EC2 Instance - Modify associated IAM role permissions, Detach IAM role from the EC2 instance Lambda Function - Modify IAM role associated with the Lambda Function, Change the Lambda function execution role GCP: Google Domain Users - Remove permissions from the user Google Cloud IAM Service Account - Remove permissions from the service account Google Compute Engine VM Instance - Modify associated service account permissions, Detach service account from compute resource Google Cloud Function - Change the Service Account associated with the Cloud Function, Modify associated service account permissions Google Cloud Run Service - Modify associated service account permissions, Modify the Service Account associated with the Cloud Run service
