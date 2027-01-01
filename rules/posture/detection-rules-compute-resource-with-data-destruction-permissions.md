# Compute Resource with Data Destruction Permissions
Sev: Low
Type: Detection
Cat: IDENTITY
Module: CIEM
Assets: AZURE_APP_SERVICE; AZURE_VIRTUAL_MACHINE; EC2_INSTANCE; GOOGLE_CLOUD_FUNCTION; GOOGLE_CLOUD_RUN_SERVICE; GOOGLE_COMPUTE_ENGINE_VM_INSTANCE; LAMBDA_FUNCTION; OCI_COMPUTE_INSTANCE
Clouds: AWS; AZURE; GCP; OCI
FID: 40005006
FType: Compute Resource with Data Destruction Permissions found
GenFinding: yes
Tactic: TA0040 (TA0040)
Tech: T1078.004 (T1078.004)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/compute-resource-with-data-destruction-permissions

## Description

Identifies compute resources which have Data Destruction permissions. Data Destruction permissions grant access to delete data within the environment and are generally not required by compute resources. Granting these permissions to a compute resource unnecessarily increases the blast radius in case of a compromise, allowing adversaries to delete sensitive information, potentially aiding in Denial-of-Service (DoS) and ransomware attacks. As compute resources are prone to attacks due to potential for accidental misconfigurations, they are often targeted by adversaries. As such, the minimal permissions for them to perform their intended purposes should be granted.

## Remediation

[shared B0254]
