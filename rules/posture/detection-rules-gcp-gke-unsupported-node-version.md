# GCP GKE unsupported node version
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_KUBERNETES_ENGINE_CONTAINER_CLUSTER
Clouds: GCP
FID: 60000285
FType: GCP GKE unsupported node version
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-gke-unsupported-node-version

## Description

Google Kubernetes Engine (GKE) node unsupported versions on Google Cloud Platform (GCP) create significant security risks. Using outdated versions exposes the environment to known vulnerabilities and exploits, hindering patching and leaving the cluster susceptible to attacks. GKE node version management is crucial for maintaining a secure environment. Outdated versions lack security updates and patches, increasing the risk of successful exploitation. Attackers can leverage these vulnerabilities to gain unauthorized access, potentially leading to data breaches or complete system compromise. The impact of this misconfiguration can be severe, including data loss, service disruptions, and reputational damage. Maintaining updated GKE versions is paramount for security and stability, guaranteeing access to the latest security patches and performance improvements. Regular updates minimize the attack surface and enhance overall system resilience. To mitigate this, proactively monitor GKE node versions, promptly updating to supported releases. Configure automated alerts for unsupported versions, enabling rapid response and remediation. Regularly review the Google Cloud release schedule for timely updates and plan patching accordingly.

## Remediation

Manual steps: Google Kubernetes Engine Container Cluster - Manual remediation steps: Manually upgrading your nodes: Visit the Google Kubernetes Engine Clusters menu in GCP Console. Next to the cluster you want to edit, Click the Edit button which looks like a pencil under Actions. On the Cluster details page, click the Nodes tab. In the Node Pools section, click the name of the node pool that you want to upgrade. Click the Edit button which looks like a pencil. Click "Change" under Node version. Select the desired version from the Node version drop-down list, then click "Upgrade".
