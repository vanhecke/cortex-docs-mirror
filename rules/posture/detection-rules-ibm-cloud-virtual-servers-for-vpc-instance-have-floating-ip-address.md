# IBM Cloud Virtual Servers for VPC instance have floating IP address
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: IBM_VIRTUAL_SERVER_VPC_INSTANCE
Clouds: IBM_CLOUD
FID: 60000744
FType: IBM Cloud Virtual Servers for VPC instance have floating IP address
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/ibm-cloud-virtual-servers-for-vpc-instance-have-floating-ip-address

## Description

An IBM Cloud Virtual Server for VPC instance communicates over one or more network interfaces, each holding a private address within its subnet. Attaching a floating IP to an interface assigns a routable public address, making the instance directly reachable from the internet rather than only from inside the VPC. This policy identifies running instances that have a floating IP attached to any network interface. The check reads the instance status so that only live instances are assessed, then inspects every interface for an attached floating IP. A directly addressable instance is continuously exposed to internet-wide scanning and to exploitation of any service listening on its interfaces, including management services such as SSH or RDP that were assumed to be internal. The floating IP bypasses the architectural controls that would otherwise mediate inbound access, so protection depends entirely on the instance's own security groups being correct. Public addressing also provides a direct egress path that a compromised workload can use to reach external infrastructure without traversing an inspected gateway. As a remediation, detach the floating IP from instances that do not require direct inbound access from the internet and place them behind a load balancer or reach them through a VPN or bastion host. Where a public address is genuinely needed, restrict the attached security groups to the specific ports and source ranges the workload serves.

## Remediation

Manual steps: IBM Virtual Server VPC Instance - Manual remediation steps: Log in to the IBM Cloud Console Click on 'Menu Icon' and navigate to 'VPC Infrastructure' and then 'Virtual server instances' Select the 'Virtual server instances' reported in the alert Under 'Networking' tab, click on edit icon Under 'Floating IP' dropdown, select 'Unbind current floating IP' Click on 'Save'
