# GCP Kubernetes cluster shielded GKE node with Secure Boot disabled
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_KUBERNETES_ENGINE_CONTAINER_CLUSTER
Clouds: GCP
FID: 60000515
FType: GCP Kubernetes cluster shielded GKE node with Secure Boot disabled
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-kubernetes-cluster-shielded-gke-node-with-secure-boot-disabled

## Description

Secure Boot is disabled on Google Kubernetes Engine (GKE) nodes configured with Shielded GKE, creating a security risk. Attackers could potentially modify boot components to install persistent malware or rootkits during system startup, compromising the entire node. Shielded GKE nodes enhance security by protecting against various attacks, including rootkit installation during boot. Disabling Secure Boot negates this protection, allowing malicious actors to tamper with the boot process. Compromised nodes can be used for lateral movement within the cluster, data exfiltration, or deploying further malware. The impact of this misconfiguration is significant; compromised nodes can lead to data breaches, service disruptions, and complete cluster takeover. Enabling Secure Boot verifies the digital signature of boot components, ensuring only authorized software is loaded during startup, thus mitigating these risks. To remediate, ensure Secure Boot is enabled for all Shielded GKE nodes. Regularly review and update the cluster's security configuration. Employ robust logging and monitoring to detect any unauthorized changes or suspicious activity. Implement strong access controls to restrict who can modify these settings.

## Remediation

Manual steps: Google Kubernetes Engine Container Cluster - Manual remediation steps: Note: Once a Node pool is provisioned, it cannot be updated to enable Secure Boot. You must create new Node pools within the cluster with Secure Boot enabled. You will also need to migrate workloads from existing non-conforming Node pools to the newly created Node pool, then delete the non-conforming pools. To create a nodepool with Secure Boot enabled follow the below steps, Log in to gcloud console Navigate to service 'Kubernetes Engine' Select the alerted cluster and click 'ADD NODE POOL' Ensure that the 'Enable secure boot' checkbox is checked under the 'Shielded options' in section 'Security' Click on 'CREATE'.
