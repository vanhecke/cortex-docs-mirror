# GCP GKE unsupported Master node version
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_KUBERNETES_ENGINE_CONTAINER_CLUSTER
Clouds: GCP
FID: 60000286
FType: GCP GKE unsupported Master node version
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-gke-unsupported-master-node-version

## Description

Google Kubernetes Engine (GKE) master node with unsupported versions on Google Cloud Platform (GCP) create significant security risks. Outdated master nodes lack critical security patches, increasing the likelihood of successful exploits and data breaches. GKE master nodes control access and functionality within the cluster. Running unsupported versions exposes the cluster to known vulnerabilities, potentially allowing unauthorized access, data exfiltration, and denial-of-service attacks. These attacks could compromise sensitive application data and disrupt services. The impact of this misconfiguration includes data breaches, service disruptions, and regulatory non-compliance. Maintaining updated master nodes ensures access to the latest security fixes and performance improvements, minimizing risks and maximizing operational stability. Proactive patching prevents exploitation of known vulnerabilities. To mitigate this, regularly update GKE master nodes to supported versions. Implement automated patching processes to ensure timely updates. Monitor cluster health and review Google Cloud's release schedule to proactively plan updates.

## Remediation

Manual steps: Google Kubernetes Engine Container Cluster - Manual remediation steps: Manually initiate a master upgrade: Visit the Google Kubernetes Engine Clusters menu in Google Cloud Platform Console. Click the desired cluster name. Under Cluster basics, click "Upgrade Available" next to Version. Select the desired version, then click Save Changes.
