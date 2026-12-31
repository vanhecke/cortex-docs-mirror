# GCP Firewall rule exposes GKE clusters by allowing all traffic on read-only port (10255)
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_VPC_FIREWALL_RULE
Clouds: GCP
FID: 60000667
FType: GCP Firewall rule exposes GKE clusters by allowing all traffic on read-only port (10255)
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-firewall-rule-exposes-gke-clusters-by-allowing-all-traffic-on-read-only-port-10255

## Description

Improperly configured GCP firewall rules allowing all traffic on port 10255 expose Google Kubernetes Engine (GKE) cluster configurations, potentially revealing sensitive pod information. The GKE kubelet exposes port 10255, displaying pod configurations via the /pods API endpoint. While GKE's default firewall blocks external access, a misconfigured Compute Engine VPC firewall rule permitting all inbound traffic on this port creates a significant security risk. Attackers could exploit this to access sensitive data within the pods, leading to data breaches or unauthorized access to the cluster. Exposure of pod configurations through this misconfiguration could lead to a complete compromise of the GKE cluster. Best practices mandate restricting access to this port to only trusted internal sources to minimize the attack surface and protect sensitive application data. Limiting access ensures that only authorized entities can view cluster configurations. To mitigate this, avoid allowing inbound traffic on port 10255 in the VPC firewall rules, unless specific, trusted internal IP ranges require access. Implement strict least privilege access control, only allowing necessary traffic. Regularly review and audit firewall rules to identify and remediate any misconfigurations promptly.

## Remediation

As port 10255 exposes sensitive information of GKE pod configuration it is recommended to disable this firewall rule. Otherwise, remove the overly permissive source IPs following below steps, Login to GCP Console Navigate to 'VPC Network'(Left Panel) Go to the 'Firewall' section (Left Panel) Click on the reported Firewall rule Click on 'EDIT' Modify Source IP ranges to specific IP Click on 'SAVE'.
