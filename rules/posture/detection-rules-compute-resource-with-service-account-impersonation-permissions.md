# Compute Resource with Service Account Impersonation Permissions
Sev: Low
Type: Detection
Cat: IDENTITY
Module: CIEM
Assets: AZURE_APP_SERVICE; AZURE_VIRTUAL_MACHINE; EC2_INSTANCE; GOOGLE_CLOUD_FUNCTION; GOOGLE_CLOUD_RUN_SERVICE; GOOGLE_COMPUTE_ENGINE_VM_INSTANCE; LAMBDA_FUNCTION; OCI_COMPUTE_INSTANCE
Clouds: AWS; AZURE; GCP; OCI
FID: 40005011
FType: Compute Resource with Service Account Impersonation Permissions found
GenFinding: yes
Tactic: TA0040 (TA0040)
Tech: T1078.004 (T1078.004)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/compute-resource-with-service-account-impersonation-permissions

## Description

Identifies compute resources which have Service Account Impersonation permissions. Service Account Impersonation permissions grant the ability to perform actions under the pretense of the target service account's permissions and are generally not required by compute resources. Granting these permissions to a compute resource unnecessarily increases the blast radius in case of a compromise, allowing adversaries access to both the compute's original set of permissions as well as the target service account's permissions. As compute resources are prone to attacks due to potential for accidental misconfigurations, they are often targeted by adversaries. As such, the minimal permissions for them to perform their intended purposes should be granted.

## Remediation

[shared B0258]
