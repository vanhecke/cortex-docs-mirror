# GCP VM Instances without any Custom metadata information
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_COMPUTE_ENGINE_VM_INSTANCE
Clouds: GCP
FID: 60000069
FType: GCP VM Instances without any Custom metadata information
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-vm-instances-without-any-custom-metadata-information

## Description

GCP VM instances lacking custom metadata pose a significant security risk. These instances become difficult to identify and manage, hindering security monitoring and incident response. The absence of custom metadata impacts operational efficiency and security posture. Without identifying metadata, tracking instances across projects, environments, or deployments is challenging. This misconfiguration increases the difficulty of identifying compromised instances or those exhibiting suspicious behavior. Attackers can exploit this lack of visibility to maintain persistence or perform lateral movement undetected. This lack of metadata increases the time required for incident response and remediation. It also makes it difficult to implement effective access controls and resource management. The inability to quickly identify and categorize instances hampers security analysis, potentially leading to prolonged breaches and increased damage. To mitigate this risk, ensure all GCP VM instances have custom metadata tags. Regularly review and update metadata to maintain accuracy and relevance.

## Remediation

Manual steps: Google Compute Engine VM Instance - Manual remediation steps: Login to GCP Console and from Compute, select Compute Engine. Select the identified VM instance to see the details. In the details page, click on Edit and navigate to Custom metadata section. Add the appropriate Key:Value information and save.
