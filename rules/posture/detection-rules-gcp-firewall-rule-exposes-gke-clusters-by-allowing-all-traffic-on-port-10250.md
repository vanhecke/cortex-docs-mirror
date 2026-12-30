# GCP Firewall rule exposes GKE clusters by allowing all traffic on port 10250

ID: posture/detection-rules-gcp-firewall-rule-exposes-gke-clusters-by-allowing-all-traffic-on-port-10250
Severity: Medium
Type: Detection
MITRE: T1686.001 (T1686.001) (T1686.001)
Tactics: TA0112 (TA0112) (TA0112)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

GCP firewall rules permitting all traffic on port 10250 expose Google Kubernetes Engine (GKE) clusters to unauthorized access, creating a significant security risk. The kubelet, a critical component of GKE, uses port 10250 for communication with the kube-apiserver. Exposing this port publicly allows attackers to potentially execute arbitrary commands or retrieve sensitive logs from GKE nodes. This misconfiguration bypasses intended security controls, enabling unauthorized access and control of the cluster. Compromising this port could lead to complete cluster takeover, data exfiltration, and disruption of services. Restricting access to port 10250 is crucial for maintaining the integrity and confidentiality of the GKE environment. Implementing least privilege ensures only authorized entities can interact with the kubelet. Mitigate this risk by creating firewall rules that restrict inbound traffic on port 10250 to only trusted IP addresses or internal networks. Regularly review and update firewall rules to reflect current security requirements.

## Response

Manual steps: Google VPC Firewall Rule - Manual remediation steps: As port 10250 exposes sensitive information of GKE pod configuration it is recommended to disable this firewall rule. Otherwise, remove the overly permissive source IPs following the below steps, Login to GCP Console Navigate to 'VPC Network'(Left Panel) Go to the 'Firewall' section (Left Panel) Click on the reported Firewall rule Click on 'EDIT' Modify Source IP ranges to specific IP Click on 'SAVE'.
