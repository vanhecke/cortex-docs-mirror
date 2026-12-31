# IBM Cloud ACL for VPC with overly permissive egress rule
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: IBM_NETWORKING_NETWORK_ACL
Clouds: IBM_CLOUD
FID: 60000789
FType: IBM Cloud ACL for VPC with overly permissive egress rule
GenFinding: yes
Tactic: TA0001 (TA0001)
Tech: T1190 (T1190)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/ibm-cloud-acl-for-vpc-with-overly-permissive-egress-rule

## Description

An IBM Cloud VPC network ACL is a stateless packet filter applied at the subnet boundary, holding an ordered list of rules that allow or deny traffic by direction, source, destination and protocol. Outbound rules govern traffic leaving the subnet. A destination of 0.0.0.0/0 on an allow rule matches every possible destination address on the internet. This policy identifies network ACLs containing an outbound rule that allows traffic to any destination. The check inspects every rule attached to each ACL and reports those ACLs that have at least one rule combining an allow action, an outbound direction and a destination of 0.0.0.0/0. Unrestricted egress is the channel through which a compromised workload exfiltrates data and reaches its command and control infrastructure. Perimeter controls are usually built to stop inbound intrusion, so an attacker who has already landed inside the subnet depends on open egress to make the intrusion profitable, whether by transferring databases outward, downloading additional tooling, or maintaining an interactive channel. Constraining egress to known destinations is what converts a successful intrusion into a contained one. As a remediation, replace the blanket outbound allow rule with rules that permit only the destinations and ports the workload genuinely requires, such as specific service endpoints, update repositories and partner networks. Where broad egress cannot be avoided immediately, route it through a proxy or firewall that logs and inspects the traffic, and keep the ACL rules under periodic review.

## Remediation

Manual steps: IBM Networking Network ACL - Manual remediation steps: Before making any changes, please check the impact to your applications/services. If the VPC ACL reported indeed need to restrict all traffic, follow the instructions below: Log in to the IBM Cloud Console Click on 'Menu Icon' and navigate to 'VPC Infrastructure' and then 'Access control lists' Select the Access control list reported in the alert Go to 'Outbound rules' under 'Rules' tab Click on three dots on the right corner of a row containing rule that has 'Destination Type' as 'Any' or 'IP or CIDR' as '0.0.0.0/0' Click on 'Delete'
