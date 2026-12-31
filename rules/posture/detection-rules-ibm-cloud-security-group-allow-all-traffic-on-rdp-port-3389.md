# IBM Cloud Security Group allow all traffic on RDP port (3389)
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: IBM_NETWORKING_SECURITY_GROUP
Clouds: IBM_CLOUD
FID: 60000743
FType: IBM Cloud Security Group allow all traffic on RDP port (3389)
GenFinding: yes
Tactic: TA0001 (TA0001)
Tech: T1190 (T1190)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/ibm-cloud-security-group-allow-all-traffic-on-rdp-port-3389

## Description

An IBM Cloud VPC security group is a stateful firewall attached to network interfaces, with inbound rules that name a remote, a protocol and a port range. A remote of 0.0.0.0/0 matches every address on the internet, and a rule whose protocol is all permits every port, including the Remote Desktop Protocol port 3389. This policy identifies security groups with an inbound rule that accepts traffic from any source to the RDP port. A rule qualifies when it permits all protocols, or when its port range covers 3389. RDP exposed to the internet is among the most reliably exploited entry points into a network. The port is scanned continuously, and an exposed service immediately draws credential stuffing and brute force traffic against accounts that frequently use reusable passwords. A successful login yields an interactive desktop session on the host rather than a narrow application foothold, which is why internet-facing RDP recurs as the initial access vector in ransomware intrusions and why it is rarely appropriate to expose it directly. As a remediation, remove the rule or narrow its remote to the specific administrative CIDR ranges that require RDP, and provide operator access through a VPN or bastion host instead. Where a blanket allow-all rule is present, replace it with explicit rules covering only the ports the workload genuinely serves.

## Remediation

Manual steps: IBM Networking Security Group - Manual remediation steps: Before making any changes, please check the impact to your applications/services. If the Security Groups reported indeed need to restrict all traffic, follow the instructions below: Log in to the IBM Cloud Console Click on 'Menu Icon' and navigate to 'VPC Infrastructure' and then 'Security Groups' Select the 'Security Groups' reported in the alert Go to 'Inbound rules' under 'Rules' tab Click on three dots on the right corner of a row containing rule that has 'Source type' as 'Any' and 'Value' as 3389 (or range containing 3389) Click on 'Delete'
