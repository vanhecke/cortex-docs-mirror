# Compute Resource with Deployment Manager Permissions
Sev: Low
Type: Detection
Cat: IDENTITY
Module: CIEM
Assets: AZURE_APP_SERVICE; AZURE_VIRTUAL_MACHINE; EC2_INSTANCE; GOOGLE_CLOUD_FUNCTION; GOOGLE_CLOUD_RUN_SERVICE; GOOGLE_COMPUTE_ENGINE_VM_INSTANCE; LAMBDA_FUNCTION; OCI_COMPUTE_INSTANCE
Clouds: AWS; AZURE; GCP; OCI
FID: 40005041
FType: Compute Resource with deployment manager permissions found
GenFinding: yes
Tactic: TA0040 (TA0040)
Tech: T1078.004 (T1078.004)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/compute-resource-with-deployment-manager-permissions

## Description

Identifies compute resources which have Deployment Manager permissions. Deployment Manager permissions grant access to manage Deployment Manager resources and are generally not required by compute resources. Granting these permissions to a compute resource unnecessarily increases the blast radius in case of a compromise, allowing adversaries to potentially access, modify or delete resources within the environment. As compute resources are prone to attacks due to potential for accidental misconfigurations, they are often targeted by adversaries. As such, the minimal permissions for them to perform their intended purposes should be granted.

## Remediation

[shared B0254]
