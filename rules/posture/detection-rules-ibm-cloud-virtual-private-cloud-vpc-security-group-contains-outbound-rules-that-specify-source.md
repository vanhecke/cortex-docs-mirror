# IBM Cloud Virtual Private Cloud (VPC) security group contains outbound rules that specify source IP 8.8.8.8/32 to DNS port
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: IBM_NETWORKING_SECURITY_GROUP
Clouds: IBM_CLOUD
FID: 60000774
FType: IBM Cloud Virtual Private Cloud (VPC) security group contains outbound rules that specify source IP 8.8.8.8/32 to DNS port
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/ibm-cloud-virtual-private-cloud-vpc-security-group-contains-outbound-rules-that-specify-source

## Description

An IBM Cloud VPC security group is a stateful firewall attached to network interfaces, and its outbound rules control which destinations a workload may contact. A rule naming the remote 8.8.8.8/32 on port 53 permits DNS queries to a specific public resolver operated outside the organisation. This policy identifies security groups with an outbound rule that allows traffic to 8.8.8.8, written either as the 8.8.8.8/32 CIDR or as the single address 8.8.8.8, on the DNS port. A rule qualifies when it permits all protocols, or when it is a TCP or UDP rule whose port range includes 53, including ranges that start or end exactly at 53. Sending DNS to an external public resolver bypasses the organisation's own DNS infrastructure and the controls built around it. Internal name resolution policies, malicious-domain blocklists and query logging all stop applying, so an early and highly informative signal of compromise is lost precisely when it matters. The same path is attractive to an attacker for exfiltration, because DNS tunnelling can carry data out through a channel that is widely permitted and rarely inspected, and a destination outside the organisation cannot be subjected to inspection. As a remediation, remove the outbound rule to the external resolver and direct DNS traffic to the VPC's own DNS service or to an approved internal resolver. Where an external resolver is genuinely required, route the queries through a controlled forwarder that applies filtering and retains query logs.

## Remediation

Manual steps: IBM Networking Security Group - Manual remediation steps: Before making any changes, please check the impact to your applications/services. If the Security Groups reported indeed need to restrict all traffic, follow the instructions below: Log in to the IBM Cloud Console Click on 'Menu Icon' and navigate to 'VPC Infrastructure' and then 'Security Groups' Select the 'Security Groups' reported in the alert Go to 'Outbound rules' under 'Rules' tab Click on three dots on the right corner of a row containing rule that has 'Destination type' as 'Any' and 'Value' as 53 (or range containing 53) Click on 'Delete'
