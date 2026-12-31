# OCI Kubernetes Engine Cluster boot volume is not configured with in-transit data encryption
Sev: High
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: OCI_CONTAINERS_ARTIFACTS_KUBERNETES_CLUSTER_NODEPOOL
Clouds: OCI
FID: 60000710
FType: OCI Kubernetes Engine Cluster boot volume is not configured with in-transit data encryption
GenFinding: yes
Tactic: TA0040 (TA0040)
Tech: T1486 (T1486)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/oci-kubernetes-engine-cluster-boot-volume-is-not-configured-with-in-transit-data-encryption

## Description

Unencrypted OCI Kubernetes Engine cluster boot volumes expose sensitive data during transit, increasing the risk of data breaches. OCI Kubernetes Engine clusters utilize boot volumes to store critical system information. Disabling in-transit encryption for these volumes leaves data vulnerable while traveling between the instance and the boot volume, potentially allowing attackers to intercept sensitive data during transit. This bypasses the inherent security of the internal network. A successful attack could lead to unauthorized access to sensitive data stored on the boot volume, resulting in data loss, regulatory fines, and reputational damage. Implementing in-transit encryption is crucial for maintaining data confidentiality and integrity, ensuring that only authorized entities can access sensitive information. To mitigate this risk, ensure all OCI Kubernetes Engine cluster boot volumes are configured with in-transit encryption. Regularly review cluster configurations and implement automated checks to detect and remediate any misconfigurations. Enable logging and monitoring to detect any unauthorized access attempts.

## Remediation

Manual steps: OCI Containers Artifacts Kubernetes Cluster Nodepool - Manual remediation steps: Log in to OCI console Go to Developer Services -> Kubernetes Clusters (OKE) Click on the Kubernetes Clusters you wanted to modify Click on 'Node pools' Click on the reported node pool On the 'Node pool details' page, click on the 'Edit' button. On the 'Edit node pool' dialog; under 'Boot volume' section, select 'Use in-transit encryption' option Click on the 'Save Changes' button.
