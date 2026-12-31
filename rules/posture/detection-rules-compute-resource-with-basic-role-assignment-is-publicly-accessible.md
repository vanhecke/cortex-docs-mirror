# Compute Resource with Basic Role Assignment is Publicly Accessible
Sev: High
Type: Detection
Cat: IDENTITY
Module: CIEM
Assets: AZURE_APP_SERVICE; AZURE_VIRTUAL_MACHINE; GOOGLE_CLOUD_FUNCTION; GOOGLE_CLOUD_RUN_SERVICE; GOOGLE_COMPUTE_ENGINE_VM_INSTANCE
Clouds: AZURE; GCP
FID: 40005514
FType: Compute resource with basic role assignment is publicly accessible found
GenFinding: yes
Tactic: TA0001 (TA0001)
Tech: T1190 (T1190)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/compute-resource-with-basic-role-assignment-is-publicly-accessible

## Description

Identifies compute resources which are assigned a basic role and publicly accessible. This could allow an initial access vector to potential adversaries with substantial impact due to the broad permissions generally granted by basic roles.

## Remediation

GCP: Google Compute Engine VM Instance - Modify associated service account permissions, Detach service account from compute resource, Remove the public access rules from the VM Google Cloud Function - Change the Service Account associated with the Cloud Function, Modify associated service account permissions Google Cloud Run Service - Modify associated service account permissions, Modify the Service Account associated with the Cloud Run service AZURE: Azure Virtual Machine - Detach associated User Assigned Identities from the virtual machine, Disable System Assigned Managed Identities for the virtual machine Azure App Service - Disable System Assigned Managed Identities for the application, Detach associated User Assigned Identities from the app service
