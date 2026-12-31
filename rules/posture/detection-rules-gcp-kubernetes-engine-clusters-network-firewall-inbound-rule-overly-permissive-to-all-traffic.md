# GCP Kubernetes Engine Clusters network firewall inbound rule overly permissive to all traffic
Sev: High
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_VPC_FIREWALL_RULE
Clouds: GCP
FID: 60000262
FType: GCP Kubernetes Engine Clusters network firewall inbound rule overly permissive to all traffic
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-kubernetes-engine-clusters-network-firewall-inbound-rule-overly-permissive-to-all-traffic

## Description

Overly permissive inbound firewall rules on Google Kubernetes Engine (GKE) clusters allow unrestricted internet access, exposing the cluster to unauthorized access and potential compromise. This misconfiguration leaves the cluster vulnerable to various attacks, including brute-force attacks targeting application services or the Kubernetes control plane itself. GKE clusters rely on firewall rules to control network access. Allowing all inbound traffic from the public internet bypasses these security controls, creating a significant risk. Attackers can exploit this to gain unauthorized access, potentially leading to data breaches, system compromise, and lateral movement within the cluster. This significantly increases the attack surface. The impact of this misconfiguration includes complete cluster compromise, data exfiltration, and disruption of services. Strict inbound firewall rules are critical for minimizing the attack surface and ensuring only authorized traffic reaches the cluster. Implementing least privilege access principles is crucial for effective security. To mitigate this, restrict inbound firewall rules to only necessary ports and IP addresses. Allow only essential services access from trusted IP ranges. Regularly review and update firewall rules to reflect changing needs and security best practices. Employ robust intrusion detection systems and logging to detect and respond to suspicious activity.

## Remediation

Login to GCP Portal Go to VPC network (Left Panel) Select Firewall rules Click on the reported firewall rule Click on the 'EDIT' button Change the 'Source IP ranges' other than '0.0.0.0/0' Click on 'Save'
