# OCI Load balancer not configured with Network Security Groups
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: OCI_NETWORKING_LOAD_BALANCER
Clouds: OCI
FID: 60000964
FType: OCI Load balancer not configured with Network Security Groups
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/oci-load-balancer-not-configured-with-network-security-groups

## Description

Load balancers lacking Network Security Groups (NSGs) are vulnerable to unauthorized access and attacks. Oracle Cloud Infrastructure (OCI) Load Balancers, when deployed without NSGs, allow unrestricted inbound and outbound network traffic. This exposes the load balancer and potentially the resources it manages to malicious actors. Untrusted IPs can freely access the load balancer, leading to data breaches, service disruptions, or complete system compromise. The impact of this misconfiguration is significant, ranging from unauthorized access to critical resources to complete service outages. Implementing NSGs is crucial for isolating the load balancer and controlling network access, minimizing the attack surface. This best practice ensures that only permitted traffic reaches the load balancer. To mitigate this risk, configure NSGs on all OCI Load Balancers. Define rules within the NSG to permit only necessary inbound and outbound traffic. Regularly review and update these rules to reflect evolving security needs and address any potential misconfigurations. Employ a least privilege approach, granting only the minimum necessary access.

## Remediation

Log in to OCI console Go to Networking -> Load Balancers Click on the reported load balancer NOTE: Before you update load balancer with Network security group, make sure you have a restrictive Network Security Group already created with only specific traffic ports based on requirements. On the 'Load Balancer Details' page, click on the 'Edit' button next to 'Network Security Groups' to make the changes. On the 'Edit Network Security Groups' dialog, select the restrictive Network Security Group and click on the 'Save Changes' button.
