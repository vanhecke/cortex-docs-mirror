# GCP Kubernetes cluster node auto-upgrade configuration disabled

ID: posture/detection-rules-gcp-kubernetes-cluster-node-auto-upgrade-configuration-disabled
Severity: Low
Type: Detection
MITRE: T1685 (T1685) (T1685)
Tactics: TA0112 (TA0112) (TA0112)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Google Kubernetes Engine (GKE) clusters nodes with auto-upgrade configuration disabled introduces a significant security risk. Clusters with outdated nodes become vulnerable to known exploits and zero-day attacks targeting older Kubernetes versions or underlying operating system components. GKE's node auto-upgrade feature ensures that worker nodes are automatically updated to the latest version compatible with the cluster's master. Disabling this setting prevents critical security patches from being applied, leaving the cluster susceptible to compromise. Attackers could exploit these vulnerabilities to gain unauthorized access, steal data, or disrupt services. The impact of this misconfiguration is substantial, ranging from data breaches and service disruptions to complete cluster takeover. Maintaining updated nodes is crucial for mitigating these risks and ensuring compliance with security best practices. Outdated nodes introduce a significant attack surface, increasing the likelihood of successful exploitation. To remediate this, enable automatic node upgrades for all GKE clusters. Regularly review and update the cluster's master version to benefit from the latest security enhancements. Implement robust monitoring and alerting mechanisms to detect and respond promptly to any unexpected changes or security incidents.

## Response

Manual steps: Google Kubernetes Engine Container Cluster - Manual remediation steps: Log in to Google cloud console Navigate to Google Kubernetes Engine, click on 'Clusters' to get the list Click on the alerted cluster and go to section 'Node pools' Click on a node pool to ensure 'Auto-upgrade' is enabled in the 'Management' section To modify click on the 'Edit' button at the top To enable the configuration click on the check box against 'Enable auto-upgrade' Click on 'Save' Repeat Step 4-7 for each node pool associated with the reported cluster
