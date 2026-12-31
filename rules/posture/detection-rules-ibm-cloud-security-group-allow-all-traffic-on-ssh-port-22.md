# IBM Cloud Security Group allow all traffic on SSH port (22)
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: IBM_NETWORKING_SECURITY_GROUP
Clouds: IBM_CLOUD
FID: 60000742
FType: IBM Cloud Security Group allow all traffic on SSH port (22)
GenFinding: yes
Tactic: TA0001 (TA0001)
Tech: T1190 (T1190)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/ibm-cloud-security-group-allow-all-traffic-on-ssh-port-22

## Description

An IBM Cloud VPC security group is a stateful firewall attached to network interfaces, with inbound rules that name a remote, a protocol and a port range. A remote of 0.0.0.0/0 matches every address on the internet, and a rule whose protocol is all permits every port, including the Secure Shell port 22. This policy identifies security groups with an inbound rule that accepts traffic from any source to the SSH port. A rule qualifies when it permits all protocols, or when its port range covers 22. SSH reachable from the internet is scanned continuously and attracts sustained credential stuffing and brute force attempts against any account permitting password authentication. A successful login delivers an interactive shell rather than access to one application, giving an attacker a position from which to read local credentials, reach services that trust the host, and establish persistence. Because a security group can be attached to many interfaces, one permissive rule may expose a set of machines rather than a single workload. As a remediation, narrow the rule's remote to the specific administrative CIDR ranges that require SSH, or remove it and provide access through a VPN or bastion host. Disable password authentication in favour of key-based login on hosts that must accept SSH, and replace any blanket allow-all rule with explicit per-port rules.

## Remediation

Manual steps: IBM Networking Security Group - Manual remediation steps: Before making any changes, please check the impact to your applications/services. If the Security Groups reported indeed need to restrict all traffic, follow the instructions below: Log in to the IBM Cloud Console Click on 'Menu Icon' and navigate to 'VPC Infrastructure' and then 'Security Groups' Select the 'Security Groups' reported in the alert Go to 'Inbound rules' under 'Rules' tab Click on three dots on the right corner of a row containing rule that has 'Source type' as 'Any' and 'Value' as 22 (or range containing 22) Click on 'Delete'
