# GCP Kubernetes Engine Clusters have HTTP load balancing disabled

ID: posture/detection-rules-gcp-kubernetes-engine-clusters-have-http-load-balancing-disabled
Severity: Medium
Type: Detection
MITRE: T1685 (T1685) (T1685)
Tactics: TA0112 (TA0112) (TA0112)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

GCP Kubernetes Engine clusters lacking HTTP load balancing are vulnerable to unauthorized access and inefficient resource utilization. The Kubernetes Engine's HTTP load balancing feature terminates unauthorized HTTP/HTTPS requests before reaching application instances. Disabling it exposes applications directly to the internet, bypassing security checks and potentially leading to attacks or data breaches. Inefficient load balancing also increases latency and reduces overall performance. Without HTTP load balancing, attackers can directly access application instances, potentially leading to data exfiltration, service disruptions, and complete compromise. Enabling HTTP load balancing ensures that only authorized traffic reaches your applications, enhancing security and improving resource utilization. To mitigate this misconfiguration, ensure HTTP load balancing is enabled for all GCP Kubernetes Engine clusters. Regularly review cluster configurations and implement automated checks to detect and promptly remediate any instances where HTTP load balancing is disabled. Consider integrating this check into your existing security monitoring systems.

## Response

Manual steps: Google Kubernetes Engine Container Cluster - Manual remediation steps: Login to GCP Portal Go to Kubernetes Engine (Left Panel) Select Kubernetes clusters From the list of clusters, choose the reported cluster Click on EDIT button Set 'HTTP load balancing' to Enabled Click on Save
