# IBM Cloud Virtual Private Cloud (VPC) Subnet has public gateways attached
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: IBM_NETWORKING_SUBNET
Clouds: IBM_CLOUD
FID: 60000760
FType: IBM Cloud Virtual Private Cloud (VPC) Subnet has public gateways attached
GenFinding: yes
Tactic: TA0001 (TA0001)
Tech: T1190 (T1190)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/ibm-cloud-virtual-private-cloud-vpc-subnet-has-public-gateways-attached

## Description

An IBM Cloud VPC subnet carries no route to the internet by default. Attaching a public gateway gives every instance in that subnet outbound internet connectivity using network address translation, without requiring each instance to hold its own floating IP address. The attachment is recorded as a public gateway reference on the subnet. This policy identifies VPC subnets that have a public gateway attached. The check reads the public gateway reference on each subnet and reports those where one is present. A public gateway grants unrestricted outbound internet access to every workload in the subnet at once, including resources such as database tiers and internal services that should have no route off the private network. That egress path is what a compromised workload uses to reach command and control infrastructure, download additional tooling and transfer data outward, so its presence converts an otherwise contained intrusion into one that can be operated remotely. Because the gateway applies at subnet scope, the exposure is granted collectively rather than per workload. As a remediation, detach the public gateway from subnets whose workloads do not require outbound internet access, and place resources that genuinely need egress in a dedicated subnet. Where controlled egress is required, route it through a NAT or proxy tier that logs and filters the traffic rather than granting direct access.

## Remediation

Manual steps: IBM Networking Subnet - Manual remediation steps: Log in to the IBM Cloud Console Click on 'Menu Icon' and navigate to 'VPC Infrastructure' and then 'Public Gateways' Select the 'Public Gateway' reported in the alert From the drop down select Detach Safely detach the public gateway and then delete the public gateway
