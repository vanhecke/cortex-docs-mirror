# GCP Kubernetes Engine cluster not using Release Channel for version management
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_KUBERNETES_ENGINE_CONTAINER_CLUSTER
Clouds: GCP
FID: 60000513
FType: GCP Kubernetes Engine cluster not using Release Channel for version management
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-kubernetes-engine-cluster-not-using-release-channel-for-version-management

## Description

GCP Kubernetes Engine clusters lacking a defined release channel for version management pose a significant security risk. Improper version control can leave clusters vulnerable to known exploits and unpatched vulnerabilities. Kubernetes Engine clusters without a specified release channel (like 'Regular' or 'Stable') risk deploying outdated or unstable versions. This increases exposure to security threats due to unpatched vulnerabilities and lack of critical updates. Attackers could exploit these vulnerabilities to gain unauthorized access or compromise the cluster's resources. Uncontrolled version updates lead to unpredictable behavior, potential service outages, and increased maintenance overhead. Using a defined release channel ('Regular' or 'Stable') provides a predictable update cadence, minimizing disruptions and improving overall security posture. Consistent version management enables timely patching of critical security flaws and reduces the attack surface. To mitigate this, ensure all GCP Kubernetes Engine clusters subscribe to either the 'Regular' or 'Stable' release channel. Regularly review and update cluster versions according to the chosen channel's schedule. Implement automated patching mechanisms to streamline the update process and minimize downtime.

## Remediation

Log in to gcloud console Navigate to service 'Kubernetes Engine' From the list of available clusters, select the reported cluster Go to the 'Release channel' configuration To edit, Click on the 'UPGRADE AVAILABLE' or 'Edit release channel'(Whichever available) In the 'Edit version' pop-up, select the required release channel(Regular Channel/ Stable Channel/ Rapid Channel) from the 'Release channel' dropdown Click on 'SAVE CHANGES' or 'CHANGE'. Know more on Release Channels here: https://cloud.google.com/kubernetes-engine/docs/concepts/release-channels
