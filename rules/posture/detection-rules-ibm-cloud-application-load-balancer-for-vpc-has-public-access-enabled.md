# IBM Cloud Application Load Balancer for VPC has public access enabled
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: IBM_LOAD_BALANCER_VPC_LOAD_BALANCER
Clouds: IBM_CLOUD
FID: 60000753
FType: IBM Cloud Application Load Balancer for VPC has public access enabled
GenFinding: yes
Tactic: TA0001 (TA0001)
Tech: T1190 (T1190)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/ibm-cloud-application-load-balancer-for-vpc-has-public-access-enabled

## Description

An IBM Cloud Application Load Balancer for VPC can be provisioned as public or private. A public load balancer is assigned routable public IP addresses and a DNS hostname that resolve from the internet, so any client on the internet can open a connection to its listeners. A private load balancer is reachable only from within the VPC and connected networks. This policy identifies application load balancers in the online operating state that are provisioned as public. The check reads the profile family and operating status so that only live application load balancers are assessed, then reports those where the is_public attribute is true. A public load balancer places the application it fronts directly on the internet, where it is continuously reachable by automated scanning and exploitation. Every weakness behind it becomes remotely accessible, including unauthenticated endpoints, administrative interfaces that were assumed to be internal, and weaknesses in the application stack. Internet exposure also removes the network barrier that would otherwise force an attacker to first obtain a foothold inside the VPC, and it widens the surface available for volumetric and application-layer denial of service. As a remediation, confirm whether the workload genuinely requires internet exposure. If it does not, recreate the load balancer as private, since the public or private setting is fixed at creation time. If public access is required, place a web application firewall and DDoS protection in front of it and restrict the listeners to the specific ports and protocols the application serves.

## Remediation

Manual steps: IBM Load Balancer VPC Load Balancer - Manual remediation steps: A Load balancer can be made private only at the time of creation. To create a private application load balancer, follow below URL: https://cloud.ibm.com/docs/vpc?topic=vpc-load-balancer&interface=ui Make sure to select 'Private' for load balancer 'Type' under 'details' section. Note: Please make sure to create new load balancer in accordance with alerted resource. Also update load balancer reference at all the clients/places of usage with newly created load balancer.
