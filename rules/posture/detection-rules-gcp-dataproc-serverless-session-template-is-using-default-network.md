# GCP Dataproc Serverless Session template is using default network
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GCLOUD_DATAPROC_SERVERLESS_SESSION_TEMPLATE
Clouds: GCP
FID: 60001537
FType: GCP Dataproc Serverless Session template is using default network
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-dataproc-serverless-session-template-is-using-default-network

## Description

Dataproc Serverless session templates utilizing the default network in GCP pose a significant security risk. The default network lacks the necessary security controls and isolation for production workloads, increasing the attack surface. GCP's default network offers broad access between resources, enabling unauthorized communication between instances. This lack of segmentation and inherent misconfiguration increases the risk of data breaches and lateral movement if an attacker compromises a single instance. Without customized firewall rules and network policies, the default network's open nature is easily exploited. The impact of this misconfiguration is substantial, potentially leading to unauthorized data access, system compromise, and significant business disruption. Implementing a custom Virtual Private Cloud (VPC) network with tailored firewall rules and appropriate subnet segmentation is crucial for mitigating these risks. This provides better control over network traffic, access, and resource isolation. To remediate this issue, use a custom VPC network and migrate Dataproc Serverless session templates to this new network. Implement appropriate firewall rules to restrict access to only authorized IP addresses and services. Segment the network using subnets to further isolate resources and enforce the principle of least privilege. Regularly review and update network configurations to maintain security posture.

## Remediation

Manual steps: GCLOUD Dataproc Serverless Session Template - Manual remediation steps: Login to the GCP console Navigate to the 'Dataproc' service In side panel, under 'Serverless', go to 'Interactive Templates' Click on the alerting session template Click 'EDIT' Under 'Network Configuration' section, select the 'Networks in this project' radio button Select appropriate 'Primary network' and 'Subnetwork' from drop down (avoid using 'default' network) Click 'SUBMIT'
