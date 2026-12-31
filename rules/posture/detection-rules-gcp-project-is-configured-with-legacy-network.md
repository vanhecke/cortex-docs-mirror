# GCP project is configured with legacy network
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_VPC_NETWORK
Clouds: GCP
FID: 60000166
FType: GCP project is configured with legacy network
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-project-is-configured-with-legacy-network

## Description

Legacy network configurations in GCP projects pose a significant security risk. Using legacy networks limits scalability and increases the attack surface due to a single point of failure and inability to implement subnetworks for improved network segmentation. Legacy networks in GCP lack the granular control offered by modern VPC networks. A single gateway IP and shared IPv4 prefix increase the risk of network exhaustion and denial-of-service attacks. Untrusted IPs accessing the single gateway could compromise the entire network. This lack of segmentation also hinders effective defense against lateral movement by attackers. Exploiting this misconfiguration could lead to complete network disruption or compromise of all resources within the legacy network. The single point of failure presented by the legacy network's single gateway significantly increases the impact of an attack, leading to extensive downtime and data breaches. Implementing modern VPC networks with subnets is crucial for enhanced security and resilience. To remediate, migrate all projects from legacy networks to Virtual Private Cloud (VPC) networks. Create multiple subnetworks within the VPC network, applying appropriate firewall rules to segment traffic and control access. Regularly review network configurations and ensure all network resources are appropriately secured and segmented. Implement monitoring to detect unusual network activity.

## Remediation

Manual steps: Google VPC Network - Manual remediation steps: For each Google Cloud Platform project, Follow the documentation and delete the reported network which is in the legacy mode: https://cloud.google.com/vpc/docs/using-legacy
